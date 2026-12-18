# JustCall MCP server

> Read calls, texts and contacts; create contacts, send SMS, update DND lists in JustCall. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by JustCall).

- Server URL: https://justcall.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/justcall/

## Connect JustCall to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name JustCall by UsefulAPI, URL https://justcall.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=JustCall%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fjustcall.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http justcall https://justcall.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install justcall@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'JustCall by UsefulAPI' https://justcall.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add justcall --url https://justcall.usefulapi.io/mcp`, then `codex mcp login justcall`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name JustCall by UsefulAPI, URL https://justcall.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name JustCall by UsefulAPI, URL https://justcall.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://justcall.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **JustCall API key** and **JustCall API secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find both in JustCall → profile icon → **APIs and Webhooks**. API access needs the Team plan or higher. Your key and secret are used only to call the API on your behalf and to derive a private account id; they are never shown to anyone.

## Example requests

- Which calls did we miss yesterday, and who called back?
- Show the texts we sent to this customer this week.
- Send a text to this contact from our main JustCall number.
- Give me call analytics for last month: volume, answer rate and average ring time.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this JustCall server only.

## Tools (18)

### Read only (11)

- `justcall_list_calls`: List calls. List calls on the account, optionally filtered by agent, direction, contact number, JustCall number and date range. Returns call ids, direction, status, duration and timestamps.
- `justcall_get_call`: Get a call. Get one call by id: duration, direction, status, timestamps, notes and disposition.
- `justcall_get_call_journey`: Get a call journey. Get the journey of a completed call: the ring and routing steps it went through. Not available while a call is in progress.
- `justcall_get_call_voice_agent`: Get voice agent data for a call. Get the AI voice agent insights and metadata for a completed call. Not available while a call is in progress.
- `justcall_get_account_call_analytics`: Get account call analytics. Get account-level call analytics for a date range: call volume, average ring time, total duration, SLA performance, connect and answer rates.
- `justcall_list_contacts`: List contacts. List contacts, optionally filtered by name, phone number or status. By default only the owner's contacts; set across\_team to include every agent's contacts.
- `justcall_get_contact`: Get a contact. Get one contact by id, including its notes and other phone numbers.
- `justcall_list_texts`: List texts. List SMS messages, optionally filtered by phone numbers, direction, content or date range.
- `justcall_get_text`: Get a text. Get one SMS by id: direction, agent number, contact number and delivery status.
- `justcall_list_text_threads`: List text threads. List SMS threads for one SMS-enabled JustCall phone number. Use justcall\_list\_phone\_numbers to find its phone\_id.
- `justcall_list_phone_numbers`: List phone numbers. List the JustCall phone numbers on the account with their ids, capabilities and assigned agents. Use these ids and numbers in the other tools.

### Changes data (3)

- `justcall_create_contact`: Create a contact. Create a contact in JustCall with a first name and phone number, and optional last name, company, email, address and notes. Creates a new record each time.
- `justcall_update_contact_status`: Update contact status. Add or remove one existing contact (by id or phone number) from the DND, DNM or blacklist lists. Adding a list twice gives the same result.
- `justcall_send_sms`: Send an SMS. Send one SMS from a JustCall number to one contact number. It is sent at once unless schedule\_at is set. A sent SMS cannot be recalled.

### Your UsefulAPI plan (4)

- `justcall_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `justcall_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the JustCall tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `justcall_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for JustCall (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `justcall_cancel_subscription`: Cancel the paid plan. Cancel every paid JustCall subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run justcall\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with JustCall in Claude or ChatGPT?

Review missed and recent calls. Trace how a call was routed. Measure call performance for a period. Read the text history with a contact. Send one SMS from a JustCall number. Create a contact and set its DND status. See [what you can do](https://usefulapi.io/justcall/#uses) for the details.

### Is this an official JustCall product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by JustCall. The server calls the JustCall API with your own JustCall access, so it sees only the data that your account can see.

### How do I connect JustCall to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **JustCall by UsefulAPI** and the URL `https://justcall.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **JustCall API key** and **JustCall API secret**. Then turn on **JustCall by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http justcall https://justcall.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/justcall/#connect).

### How do I connect JustCall to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **JustCall by UsefulAPI** and the URL `https://justcall.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **JustCall API key** and **JustCall API secret**. Then install **JustCall by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted JustCall MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **JustCall API key** and **JustCall API secret**. See [Before you connect](https://usefulapi.io/justcall/#setup) for where to find them.

### Do I put my JustCall key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **JustCall API key** and **JustCall API secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my JustCall credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the JustCall API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in JustCall.

### Can the AI change my JustCall data?

Yes, if you approve it. 3 of the 14 JustCall tools can create or change data. The other 11 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`justcall_usage_status` is free). They do not change the limits of the JustCall API, which still apply. Each subscription covers this JustCall server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `justcall_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `justcall_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `justcall_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a JustCall tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `justcall_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [JustCall MCP server page](https://usefulapi.io/justcall/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
