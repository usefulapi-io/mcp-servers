# Sympla MCP server

> List events, orders, sessions and participants, and check in attendees in Sympla. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Sympla).

- Server URL: https://sympla.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/sympla/

## Connect Sympla to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Sympla by UsefulAPI, URL https://sympla.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Sympla%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fsympla.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http sympla https://sympla.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install sympla@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Sympla by UsefulAPI' https://sympla.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add sympla --url https://sympla.usefulapi.io/mcp`, then `codex mcp login sympla`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Sympla by UsefulAPI, URL https://sympla.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Sympla by UsefulAPI, URL https://sympla.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://sympla.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Sympla access token (s_token)**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in Sympla → **Minha Conta → Integrações**. Your token is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which of our events are published, and when do they start?
- How many orders came in for this event in the last 7 days?
- Find the participant with ticket number 12345 and tell me whether they checked in.
- Show the sessions and sectors of this event's presentations.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Sympla server only.

## Tools (15)

### Read only (9)

- `sympla_list_events`: List events. List the producer's events with name, dates, venue, publication and cancel status, and public URL. Good first call to find an event id.
- `sympla_get_event`: Get an event. Get one event by its id hash: name, dates, venue, host, category, publication and cancel status.
- `sympla_list_presentations`: List presentations. List the sessions (presentations, for example dated shows or time slots) of one event with their dates and sectors.
- `sympla_get_presentation`: Get a presentation. Get one presentation (session) of an event by its numeric id, with dates and sectors.
- `sympla_list_orders`: List orders. List the orders of one event: buyer, status, dates, totals and discount code. Filter by purchase date or buyer email.
- `sympla_get_order`: Get an order. Get one order of an event by its order key: buyer, status, totals, invoice info and UTM data.
- `sympla_list_participants`: List participants. List the participants (ticket holders) of one event: name, email, ticket, presentation, order status and check-in state.
- `sympla_get_participant`: Get a participant. Get one participant of an event by participant id: name, email, ticket, order, and check-in state.
- `sympla_get_participant_by_ticket`: Find a participant by ticket. Find one participant of an event by ticket number (the code printed on the ticket): name, email, order, and check-in state.

### Changes data (2)

- `sympla_check_in_participant`: Check in a participant by ID. Mark one participant as checked in at the event, by participant id. This changes the event's check-in record and cannot be undone through this API; a second check-in returns HTTP 400.
- `sympla_check_in_by_ticket`: Check in a participant by ticket. Mark one participant as checked in at the event, by ticket number. This changes the event's check-in record and cannot be undone through this API; a second check-in returns HTTP 400.

### Your UsefulAPI plan (4)

- `sympla_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `sympla_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Sympla tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `sympla_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Sympla (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `sympla_cancel_subscription`: Cancel the paid plan. Cancel every paid Sympla subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run sympla\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Sympla in Claude or ChatGPT?

Check ticket sales for an event. Find an order by the buyer email. Look up an attendee by ticket number. Check in an attendee at the door. Review the sessions of a multi-session event. Review who has checked in. See [what you can do](https://usefulapi.io/sympla/#uses) for the details.

### Is this an official Sympla product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Sympla. The server calls the Sympla API with your own Sympla access, so it sees only the data that your account can see.

### How do I connect Sympla to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Sympla by UsefulAPI** and the URL `https://sympla.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Sympla access token (s_token)**. Then turn on **Sympla by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http sympla https://sympla.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/sympla/#connect).

### How do I connect Sympla to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Sympla by UsefulAPI** and the URL `https://sympla.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Sympla access token (s_token)**. Then install **Sympla by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Sympla MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Sympla access token (s_token)**. See [Before you connect](https://usefulapi.io/sympla/#setup) for where to find it.

### Do I put my Sympla key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Sympla access token (s_token)**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Sympla credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Sympla API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Sympla.

### Can the AI change my Sympla data?

Yes, if you approve it. 2 of the 11 Sympla tools can create or change data. The other 9 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`sympla_usage_status` is free). They do not change the limits of the Sympla API, which still apply. Each subscription covers this Sympla server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `sympla_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `sympla_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `sympla_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Sympla tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `sympla_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Sympla MCP server page](https://usefulapi.io/sympla/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
