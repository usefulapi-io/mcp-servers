# Text-Em-All MCP server

> Send and track Text-Em-All broadcasts, texts and contact lists. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Text-Em-All).

- Server URL: https://text-em-all.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/text-em-all/

## Connect Text-Em-All to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Text-Em-All by UsefulAPI, URL https://text-em-all.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Text-Em-All%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Ftext-em-all.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http text-em-all https://text-em-all.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install text-em-all@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Text-Em-All by UsefulAPI' https://text-em-all.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add text-em-all --url https://text-em-all.usefulapi.io/mcp`, then `codex mcp login text-em-all`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Text-Em-All by UsefulAPI, URL https://text-em-all.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Text-Em-All by UsefulAPI, URL https://text-em-all.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://text-em-all.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Text-Em-All application key**, **Text-Em-All secret key** and **Text-Em-All user token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Text-Em-All issues all three values. Find them in **Settings → API**. They are used only to call the API on your behalf and to derive a private account id.

## Example requests

- Show my recent broadcasts and how many people were reached.
- How many credits are left on my account?
- Which contact lists do I have, and what are their names?
- Show the delivery results for my most recent text broadcast.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr, 100,000 tool calls / month
- Max: $95/mo · $950/yr, 1,000,000 tool calls / month

Each paid plan covers this Text-Em-All server only.

## Tools (18)

### Read only (9)

- `text_em_all_get_account`: Get account settings. Fetch your Text-Em-All account settings — company/billing info plus credit balances (AvailableCallUnits, CallBalance) used for sending. Text-Em-All API: GET /v1/account. Use this first to confirm your credentials work.
- `text_em_all_list_broadcasts`: List broadcasts. List broadcasts (text + voice campaigns) as a paged Feed { Size, Items:\[...\], Previous, Next }. Text-Em-All API: GET /v1/broadcasts. Filter with equals-style `params` (e.g. BroadcastStatus=Complete) and order with `sortby`. For date-range operators (StartDate~gte~2024-01-01) use the text\_em\_all\_request escape hatch.
- `text_em_all_get_broadcast`: Get a broadcast. Fetch a single broadcast by id, including its status and summary.
- `text_em_all_get_broadcast_details`: Get broadcast delivery details. Fetch per-contact delivery details/results for a broadcast (who was reached, delivery status).
- `text_em_all_list_text_numbers`: List text numbers. List the toll-free text (SMS) numbers on your account as a Feed. Each TextNumber has a TextNumberID you need to send a 1:1 conversation text (see text\_em\_all\_send\_text\_message).
- `text_em_all_list_lists`: List contact lists. List saved contact lists (groups you can broadcast to) as a Feed; each List has a ListID/ListName. Text-Em-All API: GET /v1/lists. NOTE: inferred from the API's List model — if your account/endpoint differs, use the text\_em\_all\_request escape hatch.
- `text_em_all_get_authorization_token`: Get a user authorization token. Exchange a Text-Em-All account username + PIN/password for that user's authorization token (the value you set as TEXTEMALL\_AUTH\_TOKEN). Text-Em-All API: POST /v1/user/login. Signed with your App/Secret key only (no user token yet). Returns { AuthToken }. Use this once to bootstrap; store the token in config thereafter.
- `text_em_all_get_conversations_sso_url`: Get a single-sign-on conversations URL. Generate a single-sign-on URL to the Text-Em-All conversations UI (open in a browser/iframe). Optionally scope it to one conversation thread by passing a toll-free textNumber + the other phoneNumber. Text-Em-All API: POST /v1/singlesignon/conversations. Returns { Url }. No account data is changed.
- `text_em_all_request`: Raw read request. Power-user escape hatch: GET any Text-Em-All API path not wrapped by a dedicated tool. READ-ONLY — only GET is allowed. Pass the FULL API path after the origin, starting with a slash, INCLUDING any query string, e.g. "/v1/broadcasts?StartDate~gte~2024-01-01&sortby=-StartDate" or "/v1/textnumbers". Returns the parsed JSON.

### Changes data (5)

- `text_em_all_create_broadcast`: Send a broadcast. MUTATES Text-Em-All data AND SENDS MESSAGES (spends account credits): creates + sends a broadcast to the given contacts. Text-Em-All API: POST /v1/broadcasts. Set broadcastType to 'SMS' (a text broadcast — provide textMessage) or 'Announcement' (a voice broadcast — provide voiceText for text-to-speech, or a pre-recorded AudioID via `fields.Audio`). Contacts is a list of { primaryPhone, firstName?, lastName?, notes? }. Extra documented fields (CallerID, TextNumberID, Lists, RetryTimes, CallThrottle, MaxMessageLength, StartDate, CheckCallingWindow) go through `fields` (PascalCase). Returns the created broadcast.
- `text_em_all_send_text_message`: Send a conversation text. MUTATES Text-Em-All data AND SENDS A TEXT (spends credits): sends a 1:1 conversation text message immediately from one of your toll-free text numbers to a single contact. Text-Em-All API: POST /v1/conversations. You need a textNumberId (from text\_em\_all\_list\_text\_numbers). Returns the conversation.
- `text_em_all_create_draft_broadcast`: Create a draft broadcast. MUTATES Text-Em-All data (creates a DRAFT — does NOT send anything): stages a broadcast with the given contacts and returns a single-sign-on URL to finish + send it in the Text-Em-All UI. Safer than text\_em\_all\_create\_broadcast when a human should review before sending. Text-Em-All API: POST /v1/draftbroadcasts. Returns { SingleSignOnUrl, ... }.
- `text_em_all_add_account_user`: Add an account user. MUTATES Text-Em-All data: adds a new user to your account (a master user can do this). Text-Em-All API: POST /v1/account/users. Provide the user's fields via `fields` using the API's PascalCase names (e.g. UserName, FirstName, LastName, EmailAddress, Permissions). Returns the created user.
- `text_em_all_update_account_user`: Update an account user. MUTATES Text-Em-All data: updates an existing account user. Text-Em-All API: PUT /v1/account/users/{user\_id}. Provide the fields to change via `fields` (PascalCase, e.g. FirstName, LastName, EmailAddress, Permissions). The user\_id is never sent in the body. Returns the updated user.

### Your UsefulAPI plan (4)

- `text_em_all_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `text_em_all_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Text-Em-All tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `text_em_all_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Text-Em-All (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `text_em_all_cancel_subscription`: Cancel the paid plan. Cancel every paid Text-Em-All subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run text\_em\_all\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Text-Em-All in Claude or ChatGPT?

Review recent broadcasts and their results. Check who a broadcast reached. Check our credit balance and account settings. See our contact lists and text numbers. Send a broadcast or stage a draft. Send a one-to-one text to a contact. See [what you can do](https://usefulapi.io/text-em-all/#uses) for the details.

### Is this an official Text-Em-All product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Text-Em-All. The server calls the Text-Em-All API with your own Text-Em-All access, so it sees only the data that your account can see.

### How do I connect Text-Em-All to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Text-Em-All by UsefulAPI** and the URL `https://text-em-all.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Text-Em-All application key**, **Text-Em-All secret key** and **Text-Em-All user token**. Then turn on **Text-Em-All by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http text-em-all https://text-em-all.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/text-em-all/#connect).

### How do I connect Text-Em-All to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Text-Em-All by UsefulAPI** and the URL `https://text-em-all.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Text-Em-All application key**, **Text-Em-All secret key** and **Text-Em-All user token**. Then install **Text-Em-All by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Text-Em-All MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Text-Em-All application key**, **Text-Em-All secret key** and **Text-Em-All user token**. See [Before you connect](https://usefulapi.io/text-em-all/#setup) for where to find them.

### Do I put my Text-Em-All key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Text-Em-All application key**, **Text-Em-All secret key** and **Text-Em-All user token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Text-Em-All credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Text-Em-All API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Text-Em-All.

### Can the AI change my Text-Em-All data?

Yes, if you approve it. 5 of the 14 Text-Em-All tools can create or change data. The other 9 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`text_em_all_usage_status` is free). They do not change the limits of the Text-Em-All API, which still apply. Each subscription covers this Text-Em-All server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `text_em_all_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `text_em_all_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `text_em_all_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Text-Em-All tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `text_em_all_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Text-Em-All MCP server page](https://usefulapi.io/text-em-all/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
