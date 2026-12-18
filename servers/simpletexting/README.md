# SimpleTexting MCP server

> Send SMS/MMS, manage contacts, and read campaigns, messages and media on SimpleTexting. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by SimpleTexting).

- Server URL: https://simpletexting.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/simpletexting/

## Connect SimpleTexting to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name SimpleTexting by UsefulAPI, URL https://simpletexting.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=SimpleTexting%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fsimpletexting.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http simpletexting https://simpletexting.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install simpletexting@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'SimpleTexting by UsefulAPI' https://simpletexting.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add simpletexting --url https://simpletexting.usefulapi.io/mcp`, then `codex mcp login simpletexting`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name SimpleTexting by UsefulAPI, URL https://simpletexting.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name SimpleTexting by UsefulAPI, URL https://simpletexting.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://simpletexting.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **SimpleTexting API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in SimpleTexting → **Settings → API**. Your token is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Show 20 messages from my message history with their direction and sender.
- Check how many text segments this uses: Your order is ready for pickup.
- List immediate campaigns sent this month and show their recipient counts.
- Check whether this fits in one text: Your order is ready for pickup.
- Update the contact +1 555 010 0199: set the first name to Maria.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this SimpleTexting server only.

## Tools (15)

### Read only (9)

- `simpletexting_list_contacts`: List contacts. List the account's contacts as a paged collection, optionally filtered by a `since` cursor and sort `direction`.
- `simpletexting_get_contact`: Get contact. Get a single contact by its id or phone number, including profile fields, list memberships, and custom fields.
- `simpletexting_list_campaigns`: List campaigns. List the account's campaigns as a paged collection, optionally filtered by sending number, state, list, and start-date range. Note: only immediate campaigns are returned — scheduled/recurring campaigns are NOT included.
- `simpletexting_get_campaign`: Get campaign. Get a single campaign by its id, including its message, recipients, and status.
- `simpletexting_list_messages`: List messages. List the account's messages as a paged collection (inbound + outbound message history).
- `simpletexting_get_message`: Get message. Get a single message by its id, including its text, direction, status, and timestamps.
- `simpletexting_list_media`: List media. List the account's media items (MMS assets) as a paged collection.
- `simpletexting_get_media`: Get media. Get a single media item (MMS asset) by its id, including its URL and metadata.
- `simpletexting_evaluate_message`: Evaluate message. DRY-RUN a message body to compute its segment count, whether it sends as SMS or MMS, and its estimated cost — WITHOUT sending anything. Safe and read-only. SimpleTexting REST: POST /messages/evaluate with JSON body {text, mode?}.

### Changes data (2)

- `simpletexting_send_message`: Send message. SENDS A REAL SMS or MMS to a recipient — this MODIFIES live data and consumes message credits. Provide only the optional fields you need. SimpleTexting REST: POST /messages with JSON body {contactPhone, text, accountPhone?, mode?, subject?, fallbackText?, mediaItems?}.
- `simpletexting_update_contact`: Update contact. UPDATES a live contact — its profile fields, list memberships, and custom fields. This MODIFIES live data. Provide only the fields you want to change.

### Your UsefulAPI plan (4)

- `simpletexting_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `simpletexting_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the SimpleTexting tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `simpletexting_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for SimpleTexting (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `simpletexting_cancel_subscription`: Cancel the paid plan. Cancel every paid SimpleTexting subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run simpletexting\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with SimpleTexting in Claude or ChatGPT?

Review recent message history. Check segments and cost of a text before sending. Send a text message to a customer. Look up or update a contact. Review sent campaigns and their recipients. Find an MMS media item. See [what you can do](https://usefulapi.io/simpletexting/#uses) for the details.

### Is this an official SimpleTexting product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by SimpleTexting. The server calls the SimpleTexting API with your own SimpleTexting access, so it sees only the data that your account can see.

### How do I connect SimpleTexting to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **SimpleTexting by UsefulAPI** and the URL `https://simpletexting.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **SimpleTexting API token**. Then turn on **SimpleTexting by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http simpletexting https://simpletexting.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/simpletexting/#connect).

### How do I connect SimpleTexting to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **SimpleTexting by UsefulAPI** and the URL `https://simpletexting.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **SimpleTexting API token**. Then install **SimpleTexting by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted SimpleTexting MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **SimpleTexting API token**. See [Before you connect](https://usefulapi.io/simpletexting/#setup) for where to find it.

### Do I put my SimpleTexting key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **SimpleTexting API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my SimpleTexting credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the SimpleTexting API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in SimpleTexting.

### Can the AI change my SimpleTexting data?

Yes, if you approve it. 2 of the 11 SimpleTexting tools can create or change data. The other 9 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`simpletexting_usage_status` is free). They do not change the limits of the SimpleTexting API, which still apply. Each subscription covers this SimpleTexting server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `simpletexting_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `simpletexting_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `simpletexting_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a SimpleTexting tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `simpletexting_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [SimpleTexting MCP server page](https://usefulapi.io/simpletexting/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
