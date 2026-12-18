# Voodoo SMS MCP server

> Read Voodoo SMS credits, reports, inbox and lists; send one SMS; manage the opt-out blacklist. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Voodoo SMS).

- Server URL: https://voodoo-sms.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/voodoo-sms/

## Connect Voodoo SMS to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Voodoo SMS by UsefulAPI, URL https://voodoo-sms.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Voodoo%20SMS%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fvoodoo-sms.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http voodoo-sms https://voodoo-sms.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install voodoo-sms@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Voodoo SMS by UsefulAPI' https://voodoo-sms.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add voodoo-sms --url https://voodoo-sms.usefulapi.io/mcp`, then `codex mcp login voodoo-sms`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Voodoo SMS by UsefulAPI, URL https://voodoo-sms.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Voodoo SMS by UsefulAPI, URL https://voodoo-sms.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://voodoo-sms.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Voodoo SMS API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in the Voodoo SMS portal under **Send SMS → API SMS → RESTful API → Create New API Key** and copy it when it is shown (it is shown only once). Choose **Read-only** if you only want reports and lists, or **Read-write** to let the AI send SMS (which uses your credits). Do not lock the key to an IP address. Your key is used only to call the Voodoo SMS API on your behalf; it is never shown to anyone.

## Example requests

- How many SMS credits do I have left on my account today?
- Show delivery reports for the texts I sent recently.
- Which phone numbers are currently on my opt-out blacklist?
- What replies have come into my inbox this week?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Voodoo SMS server only.

## Tools (17)

### Read only (8)

- `voodoosms_get_credits`: Get credit balance. Get the SMS credit balance of the account. One credit pays for one 160-character SMS part (153 characters per part in a long message).
- `voodoosms_list_delivery_reports`: List delivery reports. List delivery reports of sent messages (message\_id, sender\_id, to, sent\_at, delivered\_at, price, status), optionally filtered. Use it to check whether a message was delivered. Dates accept a UNIX timestamp, ISO 8601 (2026-10-01T09:00:00+00:00) or plain English ('yesterday', '2 weeks').
- `voodoosms_list_scheduled_messages`: List scheduled messages. List SMS that were scheduled through the send API and are still waiting to go out (messages scheduled in the portal's Web SMS are not shown).
- `voodoosms_list_inbox`: List received SMS. List SMS received on the account's Virtual Mobile Numbers (replies and keyword messages). Needs a purchased number; an empty inbox returns an empty result. Dates accept a UNIX timestamp, ISO 8601 or plain English.
- `voodoosms_list_numbers`: List virtual mobile numbers. List the Virtual Mobile Numbers (VMNs) the account has purchased, used to receive SMS. Returns an empty result if there are none.
- `voodoosms_list_contact_lists`: List contact lists. List the account's contact lists (id, name, status, size, created/updated times) without their contacts. Returns an empty result if there are none.
- `voodoosms_get_contact_list`: Get contacts in a list. Get one contact list including its contacts (id, number, status, dynamic\_data, created\_at).
- `voodoosms_list_blacklist`: List blacklisted numbers. List the numbers on the account's opt-out blacklist (no SMS is ever sent to them), or look up one number (`{empty: true}` means it is not on the list). Returns an empty result when the blacklist is empty.

### Changes data (5)

- `voodoosms_send_sms`: Send an SMS to one recipient. WRITE: SENDS A REAL SMS to ONE recipient and USES THE ACCOUNT'S CREDITS (1 credit per message part, charged whether or not it is delivered; it cannot be undone). `sandbox` is required: true validates and prices the message without sending or charging, false sends it for real. Optional `schedule` queues it for later (cancel with cancel\_scheduled\_message). Do not retry after an error or timeout without checking list\_delivery\_reports / list\_scheduled\_messages, or the recipient may get it twice. One recipient per call; there is no bulk or list send.
- `voodoosms_cancel_scheduled_message`: Cancel a scheduled SMS. WRITE: cancels one SMS that was scheduled through the send API, so it will not be sent. A message that has already gone out cannot be cancelled. Whether credits are refunded for a cancelled message is not documented by the vendor.
- `voodoosms_add_to_blacklist`: Add a number to the blacklist. WRITE: adds one number to the account's opt-out blacklist; from then on no SMS is sent to it (sends to it fail with error 20). Use it for a recipient who asked to stop. This tool cannot remove a number again.
- `voodoosms_create_contact_list`: Create a contact list. WRITE: creates a new contact list with up to 500 contacts (the list name must be unique, at most 32 characters). It does not send anything.
- `voodoosms_update_contact_list`: Rename a contact list or add contacts. WRITE: renames a contact list and/or adds up to 500 contacts to it (existing contacts are not removed). Adding dynamic data needs a list created as dynamic. It does not send anything.

### Your UsefulAPI plan (4)

- `voodoosms_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `voodoosms_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Voodoo SMS tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `voodoosms_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Voodoo SMS (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `voodoosms_cancel_subscription`: Cancel the paid plan. Cancel every paid Voodoo SMS subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run voodoosms\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Voodoo SMS in Claude or ChatGPT?

Check how many SMS credits are left. Check if sent texts were delivered. Read the replies that came into your inbox. Send an SMS or cancel a scheduled one. Check or add numbers on the opt-out blacklist. Create or update contact lists. See [what you can do](https://usefulapi.io/voodoo-sms/#uses) for the details.

### Is this an official Voodoo SMS product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Voodoo SMS. The server calls the Voodoo SMS API with your own Voodoo SMS access, so it sees only the data that your account can see.

### How do I connect Voodoo SMS to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Voodoo SMS by UsefulAPI** and the URL `https://voodoo-sms.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Voodoo SMS API key**. Then turn on **Voodoo SMS by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http voodoo-sms https://voodoo-sms.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/voodoo-sms/#connect).

### How do I connect Voodoo SMS to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Voodoo SMS by UsefulAPI** and the URL `https://voodoo-sms.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Voodoo SMS API key**. Then install **Voodoo SMS by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Voodoo SMS MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Voodoo SMS API key**. See [Before you connect](https://usefulapi.io/voodoo-sms/#setup) for where to find it.

### Do I put my Voodoo SMS key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Voodoo SMS API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Voodoo SMS credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Voodoo SMS API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Voodoo SMS.

### Can the AI change my Voodoo SMS data?

Yes, if you approve it. 5 of the 13 Voodoo SMS tools can create or change data. The other 8 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`voodoosms_usage_status` is free). They do not change the limits of the Voodoo SMS API, which still apply. Each subscription covers this Voodoo SMS server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `voodoosms_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `voodoosms_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `voodoosms_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Voodoo SMS tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `voodoosms_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Voodoo SMS MCP server page](https://usefulapi.io/voodoo-sms/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
