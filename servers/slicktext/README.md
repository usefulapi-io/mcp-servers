# SlickText MCP server

> Read SlickText contacts, lists, campaigns, analytics and inbox; create and update contacts. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by SlickText).

- Server URL: https://slicktext.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/slicktext/

## Connect SlickText to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name SlickText by UsefulAPI, URL https://slicktext.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=SlickText%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fslicktext.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http slicktext https://slicktext.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install slicktext@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'SlickText by UsefulAPI' https://slicktext.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add slicktext --url https://slicktext.usefulapi.io/mcp`, then `codex mcp login slicktext`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name SlickText by UsefulAPI, URL https://slicktext.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name SlickText by UsefulAPI, URL https://slicktext.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://slicktext.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **SlickText API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

In SlickText click the **…** beside your name → **Settings → API & Webhooks → API Keys → Create API Key** (the key is shown once). This is the SlickText API for accounts created on or after January 22, 2025; older (legacy) accounts are not supported. Your key is used only to call the SlickText API on your behalf; it is never shown to anyone.

## Example requests

- How many credits do I have left this billing period?
- Show clicks and unsubscribes for text campaign ID 1042.
- How many contacts are on my VIP list, counting all statuses?
- Find the contact with phone number (615) 555-0100.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per account, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per account, 100,000 tool calls / month
- Max: $95/mo · $950/yr per account, 1,000,000 tool calls / month

Each paid plan covers this SlickText server only.

## Tools (28)

### Read only (21)

- `slicktext_get_brand`: Get the brand. Get the SlickText brand this API key belongs to: brand\_id, name, website, sending-number registration details, opt-in / double-opt-in messages, inbox settings and the message credit limit. Every other tool works within this brand.
- `slicktext_get_credit_usage`: Get message credit usage. Message credits for the current billing period: total\_credits (subscription + rollover + purchased), credits\_used, credits\_available and the credit limit.
- `slicktext_list_contacts`: List contacts. List the brand's contacts (subscribers) with name, mobile\_number, email, opt\_in\_status, source, custom\_fields and dates. Filters are exact, case-sensitive matches (SlickText has no partial search). Paged: returns count, has\_more and next\_offset.
- `slicktext_find_contact`: Find a contact by phone or email. Find contacts by mobile number or email address (exact match). A 10-digit US number is matched as +1XXXXXXXXXX, the way SlickText stores numbers. Use it before creating a contact to avoid duplicates. GET /brands/{brand\_id}/contacts?mobile\_number=… or ?email=….
- `slicktext_get_contact`: Get a contact. Get one contact by id: name, mobile\_number, email, birthdate, address, opt\_in\_status, source, custom\_fields, time zone and dates.
- `slicktext_list_custom_fields`: List custom fields. List the brand's contact custom fields: name, internal\_name (the key used in contact filters and writes), data\_type and description.
- `slicktext_list_lists`: List contact lists. List the brand's contact lists (contact\_list\_id, name, description, created). Optional exact name filter.
- `slicktext_get_list`: Get a contact list. Get one contact list by id plus its contact count (all statuses: subscribed, not subscribed, unsubscribed, blocked).
- `slicktext_list_list_contacts`: List contacts in a list. List the contacts in one contact list (paged).
- `slicktext_list_segments`: List segments. List the brand's segments (rule-based contact groups: segment\_id, name, description).
- `slicktext_list_segment_contacts`: List contacts in a segment. List the contacts that currently match one segment (paged).
- `slicktext_list_campaigns`: List campaigns. List the brand's SMS/MMS campaigns: name, body, status (e.g. draft, scheduled, queued, sent), scheduled/started/finished times, completion\_percentage and audience (lists/segments and size).
- `slicktext_get_campaign`: Get a campaign. Get one campaign by id: body, media\_url, status, audience\_size, schedule and completion.
- `slicktext_get_campaign_stats`: Get campaign performance. Performance of one campaign: contacts reached, clicks, click\_rate, unique clicks, unsubscribes, unsubscribe\_rate, orders, revenue, average order value, revenue per message, plus the campaign, its audiences and links.
- `slicktext_get_analytics`: Get brand analytics. Brand-level analytics. metric: contacts (current totals), contact\_growth, contact\_add\_delete\_events, opt\_in\_status\_events, campaigns, messages (messages sent), message\_credits, inbox\_users (assignments, closures, response times per user), inbox\_tags. Optional group (allowed per metric — contacts: source|opt\_in\_status; contact\_growth/campaigns: contact\_source; contact\_add\_delete\_events: contact\_source|type; opt\_in\_status\_events: contact\_source|contact\_unsubscribe\_source|opt\_in\_status; messages: source|status|direction|weekday; message\_credits: source|status), a start/end range, frequency (hour/day/month/year) and compare (YoY, QoQ, MoM, WoW, DoD, PoP).
- `slicktext_list_keywords`: List keywords. List the brand's text-to-join keywords (word, description, active, auto-response and opt-in messages, double opt-in).
- `slicktext_get_keyword`: Get a keyword. Get one keyword by id, including the contact\_list\_ids that people who text it are added to.
- `slicktext_list_messages`: List messages. List individual SMS/MMS messages sent and received by the brand: to, from, body, direction, source (Campaign, Keyword, InboxThread, API …), status (delivered, undelivered …), credits and the contact. Filters are exact matches; use to/from with a phone number to read one contact's history, or source=InboxThread with source\_id = a conversation id.
- `slicktext_list_conversations`: List inbox conversations. List two-way inbox conversations: status (open, pending, closed), the contact, the last message and its direction/time, assigned user, tags and unread state.
- `slicktext_get_conversation`: Get an inbox conversation. Get the content of one inbox conversation by its id (the \_id from slicktext\_list\_conversations). For the message-by-message history also call slicktext\_list\_messages with source=InboxThread and source\_id=\<conversation id\>.
- `slicktext_list_inbox_tags`: List inbox tags. List the inbox tags used to label conversations (inbox\_tag\_id, name, color, description).

### Changes data (3)

- `slicktext_create_contact`: Create a contact. WRITE: add a contact to the brand. By default the contact is created as 'not subscribed' and gets no text. Set opt\_in\_status='subscribed' ONLY for people who gave explicit permission to receive texts (SlickText has a zero-tolerance policy for unsolicited texts). force\_double\_opt\_in=true makes SlickText SEND A REAL SMS to the number asking the person to confirm. Check slicktext\_find\_contact first to avoid duplicates. WARNING: SlickText workflows can trigger on this event (Contact Created / Contact Field Changed / Contact Added to List) and may immediately SEND REAL TEXTS or take other actions configured in the brand's workflows.
- `slicktext_update_contact`: Update a contact. WRITE: change fields of an existing contact (only the fields you pass are sent). opt\_in\_status can mark a contact unsubscribed or blocked; set it to 'subscribed' ONLY when the person explicitly agreed to receive texts. WARNING: SlickText workflows can trigger on this event (Contact Created / Contact Field Changed / Contact Added to List) and may immediately SEND REAL TEXTS or take other actions configured in the brand's workflows.
- `slicktext_add_contact_to_lists`: Add a contact to lists. WRITE: add one contact to one or more contact lists (it does not change the contact's opt-in status; lists are also campaign audiences). Returns SlickText's count of memberships added. WARNING: SlickText workflows can trigger on this event (Contact Created / Contact Field Changed / Contact Added to List) and may immediately SEND REAL TEXTS or take other actions configured in the brand's workflows.

### Your UsefulAPI plan (4)

- `slicktext_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `slicktext_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the SlickText tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `slicktext_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for SlickText (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `slicktext_cancel_subscription`: Cancel the paid plan. Cancel every paid SlickText subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run slicktext\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with SlickText in Claude or ChatGPT?

Check message credits and brand analytics. See how a text campaign performed. Count contacts in your lists and segments. Review inbox conversations and messages. Check your text-to-join keywords. Find a contact, or add or update one. See [what you can do](https://usefulapi.io/slicktext/#uses) for the details.

### Is this an official SlickText product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by SlickText. The server calls the SlickText API with your own SlickText access, so it sees only the data that your account can see.

### How do I connect SlickText to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **SlickText by UsefulAPI** and the URL `https://slicktext.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **SlickText API key**. Then turn on **SlickText by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http slicktext https://slicktext.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/slicktext/#connect).

### How do I connect SlickText to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **SlickText by UsefulAPI** and the URL `https://slicktext.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **SlickText API key**. Then install **SlickText by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted SlickText MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **SlickText API key**. See [Before you connect](https://usefulapi.io/slicktext/#setup) for where to find it.

### Do I put my SlickText key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **SlickText API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my SlickText credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the SlickText API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in SlickText.

### Can the AI change my SlickText data?

Yes, if you approve it. 3 of the 24 SlickText tools can create or change data. The other 21 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`slicktext_usage_status` is free). They do not change the limits of the SlickText API, which still apply. Each subscription covers this SlickText server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `slicktext_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `slicktext_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `slicktext_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a SlickText tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `slicktext_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [SlickText MCP server page](https://usefulapi.io/slicktext/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
