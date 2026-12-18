# Accelevents MCP server

> Read attendees, sales, sessions and speakers; add speakers, remove bookmarks in Accelevents. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Accelevents).

- Server URL: https://accelevents.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/accelevents/

## Connect Accelevents to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Accelevents by UsefulAPI, URL https://accelevents.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Accelevents%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Faccelevents.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http accelevents https://accelevents.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install accelevents@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Accelevents by UsefulAPI' https://accelevents.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add accelevents --url https://accelevents.usefulapi.io/mcp`, then `codex mcp login accelevents`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Accelevents by UsefulAPI, URL https://accelevents.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Accelevents by UsefulAPI, URL https://accelevents.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://accelevents.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Accelevents enterprise API key** and **Event URL (one event on your account)**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

The key is in Accelevents → **Edit Enterprise → Integrations → API Key**. Only an owner of the enterprise can view or create it. The event URL is the last part of your event's address, for example **my-summit-2027**. Your key is used only to call the API on your behalf and to derive a private account id.

## Example requests

- How many attendees have checked in to our summit so far?
- List the sessions in the main track for next week's event.
- Which speakers have no session assigned yet?
- Show ticket sales for each ticket type, including add-ons.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Accelevents server only.

## Tools (13)

### Read only (7)

- `accelevents_list_attendees`: List attendees. List the attendees of an event with ticket status, ticket type and check-in data, paged and searchable. Personal data: names and emails.
- `accelevents_get_ticket_sales`: Get ticket sales. Get the ticket sales data shown on the event dashboard (by default ticket types; ADDON details when asked).
- `accelevents_check_recurring_event`: Check recurring event. Check whether the event is a recurring event. Returns true or false.
- `accelevents_list_sessions`: List sessions. List the sessions of an event (title, time, speakers, tracks, tags), paged and searchable.
- `accelevents_list_public_sessions`: List public sessions. List the sessions shown on the public display and portal pages, filtered by tag, track or format. Upcoming sessions by default.
- `accelevents_get_attendee_sessions`: Get an attendee's sessions. Get all sessions one attendee can see for the event, by the attendee's user id.
- `accelevents_list_speakers`: List speakers. List the speakers of an event (name, title, email, sessions), paged and searchable. Personal data: emails.

### Changes data (2)

- `accelevents_create_speaker`: Create a speaker. Create a speaker on the event. Adds a record that appears in the event's speaker list.
- `accelevents_remove_session_bookmark`: Remove a session bookmark. Unregister an attendee from a session, or remove the session from the attendee's bookmarks. Needs the session id and the attendee user id.

### Your UsefulAPI plan (4)

- `accelevents_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `accelevents_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Accelevents tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `accelevents_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Accelevents (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `accelevents_cancel_subscription`: Cancel the paid plan. Cancel every paid Accelevents subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run accelevents\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Accelevents in Claude or ChatGPT?

Check check-ins and ticket sales for an event. Build the session list for the agenda. Find speakers who have no session yet. Check the sessions one attendee can see. Add a speaker to the event. Remove an attendee from a session. See [what you can do](https://usefulapi.io/accelevents/#uses) for the details.

### Is this an official Accelevents product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Accelevents. The server calls the Accelevents API with your own Accelevents access, so it sees only the data that your account can see.

### How do I connect Accelevents to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Accelevents by UsefulAPI** and the URL `https://accelevents.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Accelevents enterprise API key** and **Event URL (one event on your account)**. Then turn on **Accelevents by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http accelevents https://accelevents.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/accelevents/#connect).

### How do I connect Accelevents to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Accelevents by UsefulAPI** and the URL `https://accelevents.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Accelevents enterprise API key** and **Event URL (one event on your account)**. Then install **Accelevents by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Accelevents MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Accelevents enterprise API key** and **Event URL (one event on your account)**. See [Before you connect](https://usefulapi.io/accelevents/#setup) for where to find them.

### Do I put my Accelevents key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Accelevents enterprise API key** and **Event URL (one event on your account)**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Accelevents credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Accelevents API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Accelevents.

### Can the AI change my Accelevents data?

Yes, if you approve it. 2 of the 9 Accelevents tools can create or change data. The other 7 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`accelevents_usage_status` is free). They do not change the limits of the Accelevents API, which still apply. Each subscription covers this Accelevents server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `accelevents_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `accelevents_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `accelevents_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Accelevents tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `accelevents_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Accelevents MCP server page](https://usefulapi.io/accelevents/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
