# Aircall MCP server

> Read calls, contacts, users, teams and numbers; tag calls and create or update contacts. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Aircall).

- Server URL: https://aircall.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/aircall/

## Connect Aircall to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Aircall by UsefulAPI, URL https://aircall.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Aircall%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Faircall.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http aircall https://aircall.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install aircall@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Aircall by UsefulAPI' https://aircall.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add aircall --url https://aircall.usefulapi.io/mcp`, then `codex mcp login aircall`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Aircall by UsefulAPI, URL https://aircall.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Aircall by UsefulAPI, URL https://aircall.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://aircall.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Aircall API ID** and **Aircall API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create an API key in Aircall → **Integrations & API → API Keys**; it gives you both an ID and a token. Your credentials are used only to call the API on your behalf and to derive a private account id; they are never shown to anyone.

## Example requests

- Show yesterday's calls with their direction and missed-call details.
- Show me the summary and action items from my most recent call.
- Which of our agents are available right now?
- Add a note to my latest call saying the customer wants a callback Friday.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr, 100,000 tool calls / month
- Max: $95/mo · $950/yr, 1,000,000 tool calls / month

Each paid plan covers this Aircall server only.

## Tools (31)

### Read only (23)

- `aircall_ping`: Ping. Health check — verify the API is reachable and the credentials are valid.
- `aircall_get_company`: Get company. Get details of the authenticated Aircall company (name, plan, usage).
- `aircall_list_users`: List users. List users (agents) in the Aircall company (id, name, email, availability).
- `aircall_get_user`: Get user. Get a single user (agent) by id.
- `aircall_list_calls`: List calls. List calls, optionally filtered by a creation-date window and ordered.
- `aircall_get_call`: Get call. Get a single call by id.
- `aircall_search_calls`: Search calls. Search calls by a free-text term (e.g. phone number, tag, direction).
- `aircall_list_numbers`: List numbers. List the phone numbers owned by the company (id, name, digits, country).
- `aircall_get_number`: Get number. Get a single phone number by id.
- `aircall_list_contacts`: List contacts. List contacts in the shared address book, optionally by creation-date window and order.
- `aircall_get_contact`: Get contact. Get a single contact by id.
- `aircall_search_contacts`: Search contacts. Search contacts by a free-text term (e.g. name, phone number, email).
- `aircall_list_tags`: List tags. List the company's call tags (id, name, color).
- `aircall_get_tag`: Get tag. Get a single tag by id.
- `aircall_list_teams`: List teams. List the company's teams and their members.
- `aircall_get_team`: Get team. Get a single team by id.
- `aircall_get_call_transcription`: Get call transcription. Get the AI-generated transcription of a completed call. Requires the company's AI Assist or AI Assist Pro add-on and an available transcript. A 403 can also indicate an inactive or unverified company; a 404 means no transcript was found.
- `aircall_get_call_sentiments`: Get call sentiments. Get the AI-generated sentiment analysis of a call (Aircall AI Voice feature).
- `aircall_get_call_topics`: Get call topics. Get the AI-detected topics of a call (Aircall AI Voice feature).
- `aircall_get_call_summary`: Get call summary. Get the AI-generated summary of a call (Aircall AI Voice feature).
- `aircall_get_call_action_items`: Get call action items. Get the AI-extracted action items / follow-ups from a call (Aircall AI Voice feature).
- `aircall_get_call_evaluations`: Get call evaluations. Get the QA scorecard evaluations of a call, scored by AI or a supervisor. Requires the company's AI Assist or AI Assist Pro add-on.
- `aircall_get_call_predicted_csat`: Get call predicted CSAT. Get the predicted customer satisfaction (CSAT) score of a call, with the drivers behind it.

### Changes data (4)

- `aircall_create_contact`: Create contact. Create a new contact in the shared address book. Aircall typically requires at least one of first\_name / last\_name / company\_name.
- `aircall_update_contact`: Update contact. Update fields on an existing contact. Only provided fields are changed.
- `aircall_add_call_comment`: Add call comment. Add a comment / note to a call.
- `aircall_tag_call`: Tag call. Apply tags to a call by tag id (get ids from aircall\_list\_tags).

### Your UsefulAPI plan (4)

- `aircall_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `aircall_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Aircall tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `aircall_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Aircall (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `aircall_cancel_subscription`: Cancel the paid plan. Cancel every paid Aircall subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run aircall\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Aircall in Claude or ChatGPT?

Review recent calls by date, number or tag. Summarize a call and list its follow-ups. Check the sentiment and topics of a call. Look up, add or update a contact. Tag a call or add a note to it. See your agents, teams and phone numbers. See [what you can do](https://usefulapi.io/aircall/#uses) for the details.

### Is this an official Aircall product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Aircall. The server calls the Aircall API with your own Aircall access, so it sees only the data that your account can see.

### How do I connect Aircall to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Aircall by UsefulAPI** and the URL `https://aircall.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Aircall API ID** and **Aircall API token**. Then turn on **Aircall by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http aircall https://aircall.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/aircall/#connect).

### How do I connect Aircall to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Aircall by UsefulAPI** and the URL `https://aircall.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Aircall API ID** and **Aircall API token**. Then install **Aircall by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Aircall MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Aircall API ID** and **Aircall API token**. See [Before you connect](https://usefulapi.io/aircall/#setup) for where to find them.

### Do I put my Aircall key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Aircall API ID** and **Aircall API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Aircall credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Aircall API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Aircall.

### Can the AI change my Aircall data?

Yes, if you approve it. 4 of the 27 Aircall tools can create or change data. The other 23 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`aircall_usage_status` is free). They do not change the limits of the Aircall API, which still apply. Each subscription covers this Aircall server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `aircall_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `aircall_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `aircall_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Aircall tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `aircall_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Aircall MCP server page](https://usefulapi.io/aircall/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
