# OpenPhone MCP server

> Send and read OpenPhone messages, calls, contacts and phone numbers. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by OpenPhone).

- Server URL: https://openphone.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/openphone/

## Connect OpenPhone to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name OpenPhone by UsefulAPI, URL https://openphone.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=OpenPhone%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fopenphone.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http openphone https://openphone.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install openphone@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'OpenPhone by UsefulAPI' https://openphone.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add openphone --url https://openphone.usefulapi.io/mcp`, then `codex mcp login openphone`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name OpenPhone by UsefulAPI, URL https://openphone.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name OpenPhone by UsefulAPI, URL https://openphone.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://openphone.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **OpenPhone API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create one in OpenPhone → **Settings → API**. Your token is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Show the recent text messages with +15555550123 on our main business number.
- Show this week's calls with +15555550123 on our main business line.
- What were the next steps from our latest call with +15555550123?
- Show the recent texts with +15555550123 on our main business number.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr, 100,000 tool calls / month
- Max: $95/mo · $950/yr, 1,000,000 tool calls / month

Each paid plan covers this OpenPhone server only.

## Tools (20)

### Read only (14)

- `openphone_list_phone_numbers`: List phone numbers. List the OpenPhone numbers in the workspace (id, number, name, formatted number, assigned users, restrictions). Usually the first call — most other tools need a phoneNumberId.
- `openphone_list_users`: List users. List workspace users (id, email, name, role). Use to find a userId for scoping other calls.
- `openphone_list_contacts`: List contacts. List contacts in the workspace, optionally filtered by external ids or sources. Returns each contact's default fields (name, company, emails, phone numbers) and custom fields.
- `openphone_get_contact`: Get a contact. Get a single contact by its id, including default fields (name, company, role, emails, phone numbers) and custom fields.
- `openphone_get_contact_custom_fields`: Get contact custom fields. List the workspace's contact custom-field definitions (name, key, type). Use the returned keys when creating contacts with custom fields.
- `openphone_list_conversations`: List conversations. List conversations (threads), most-recent activity first, optionally filtered by phone number(s), user, and created/updated date ranges. Each conversation has participants, assignee, and last-activity metadata.
- `openphone_list_messages`: List messages. List messages in a conversation between one of your OpenPhone numbers and one or more participants. Returns text, direction, status and timestamps.
- `openphone_get_message`: Get a message. Get a single message by its id (starts with 'AC').
- `openphone_list_calls`: List calls. List calls between one of your OpenPhone numbers and a participant, newest first, optionally filtered by user and created date range. Returns direction, status, duration and timestamps.
- `openphone_get_call`: Get a call. Get a single call by its id (starts with 'AC') — direction, status, duration, participants and timestamps.
- `openphone_get_call_summary`: Get a call summary. Get the AI-generated summary and next steps for a call by its id. Availability depends on your plan and whether the call was summarized.
- `openphone_get_call_transcript`: Get a call transcript. Get the transcription for a call by its id — dialogue segments with speaker, text and timestamps, plus overall status and duration.
- `openphone_get_call_recordings`: Get call recordings. Get the recordings for a call by its id — each with a URL, duration, start time and status.
- `openphone_list_webhooks`: List webhooks. List all webhooks configured in the workspace (id, url, events, status). Read-only inventory — this tool does not create or delete webhooks.

### Changes data (2)

- `openphone_send_message`: Send a text message. Send an SMS/text message from one of your OpenPhone numbers to up to 10 recipients. WRITE ACTION — this actually sends a real text message (which may incur carrier cost and requires approved A2P 10DLC registration).
- `openphone_create_contact`: Create a contact. Create a new contact in the workspace. WRITE ACTION — this adds a persistent contact record. Emails and phoneNumbers are passed as simple string arrays and stored under default field labels.

### Your UsefulAPI plan (4)

- `openphone_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `openphone_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the OpenPhone tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `openphone_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for OpenPhone (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `openphone_cancel_subscription`: Cancel the paid plan. Cancel every paid OpenPhone subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run openphone\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with OpenPhone in Claude or ChatGPT?

Catch up on a text thread with a contact. Review calls and their next steps. Look up a contact. Send a text message to customers. Add a new contact. See [what you can do](https://usefulapi.io/openphone/#uses) for the details.

### Is this an official OpenPhone product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by OpenPhone. The server calls the OpenPhone API with your own OpenPhone access, so it sees only the data that your account can see.

### How do I connect OpenPhone to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **OpenPhone by UsefulAPI** and the URL `https://openphone.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **OpenPhone API key**. Then turn on **OpenPhone by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http openphone https://openphone.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/openphone/#connect).

### How do I connect OpenPhone to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **OpenPhone by UsefulAPI** and the URL `https://openphone.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **OpenPhone API key**. Then install **OpenPhone by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted OpenPhone MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **OpenPhone API key**. See [Before you connect](https://usefulapi.io/openphone/#setup) for where to find it.

### Do I put my OpenPhone key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **OpenPhone API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my OpenPhone credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the OpenPhone API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in OpenPhone.

### Can the AI change my OpenPhone data?

Yes, if you approve it. 2 of the 16 OpenPhone tools can create or change data. The other 14 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`openphone_usage_status` is free). They do not change the limits of the OpenPhone API, which still apply. Each subscription covers this OpenPhone server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `openphone_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `openphone_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `openphone_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a OpenPhone tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `openphone_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [OpenPhone MCP server page](https://usefulapi.io/openphone/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
