# Fireflies MCP server

> Read meeting transcripts, summaries and AskFred threads, and rename meetings in Fireflies. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Fireflies).

- Server URL: https://fireflies.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/fireflies/

## Connect Fireflies to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Fireflies by UsefulAPI, URL https://fireflies.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Fireflies%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Ffireflies.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http fireflies https://fireflies.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install fireflies@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Fireflies by UsefulAPI' https://fireflies.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add fireflies --url https://fireflies.usefulapi.io/mcp`, then `codex mcp login fireflies`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Fireflies by UsefulAPI, URL https://fireflies.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Fireflies by UsefulAPI, URL https://fireflies.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://fireflies.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Fireflies API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Get the key in Fireflies under **Integrations → Fireflies API** (app.fireflies.ai/integrations). The key is used only to call the Fireflies API on your behalf; it is never shown to anyone.

## Example requests

- What were the action items from my last sales call on Fireflies?
- List my Fireflies transcripts from this week that mention pricing.
- Rename the meeting with id abc123 to Q4 pricing review.
- Summarise the AskFred thread I started yesterday on the onboarding call.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Fireflies server only.

## Tools (20)

### Read only (15)

- `fireflies_get_current_user`: Get the API key owner. Return the profile of the user who owns the API key: name, email, admin flag, minutes used and integrations.
- `fireflies_list_users`: List team users. List the users of the API key owner's team with their transcript counts and minutes used. Admin rights may be needed. Pages with offset and limit.
- `fireflies_list_transcripts`: List transcripts. List meeting transcripts, newest first, with summaries and participants. Filter by keyword, dates, host or participants. Pages with skip; use next\_skip for the next page, and it is absent at the end. For speakers and spoken sentences, call fireflies\_get\_transcript.
- `fireflies_get_transcript`: Get a transcript. Return one meeting: title, date, duration, attendees, summary and links. With include\_sentences, also return spoken sentences with speakers and times, one page at a time: follow next\_sentence\_offset until it is null.
- `fireflies_list_bites`: List bites. List bites (saved soundbites from meetings). mine=true (default) returns the API key owner's bites; my\_team includes the team's. Pages with skip; use next\_skip for the next page.
- `fireflies_get_bite`: Get a bite. Return one bite by id: its name, transcript, times, status and summary.
- `fireflies_list_contacts`: List contacts. List the people who took part in the API key owner's meetings, with their last meeting date. Pages with offset and limit; follow next\_offset.
- `fireflies_list_channels`: List channels. List the channels the API key owner can see: team channels and private channels they belong to, with members. Pages with offset and limit; follow next\_offset.
- `fireflies_get_channel`: Get a channel. Return one channel by id, with its members. The owner must be able to see the channel.
- `fireflies_list_active_meetings`: List active meetings. List meetings in progress or paused now. Regular users see their own; admins can pass another team member's email.
- `fireflies_get_analytics`: Get team meeting analytics. Return team conversation and meeting totals for a date range: meeting count, duration, questions and words per minute.
- `fireflies_list_user_groups`: List user groups. List the team's user groups with their members. mine=true returns only the groups the API key owner is in. Pages with offset and limit; follow next\_offset.
- `fireflies_list_askfred_threads`: List AskFred threads. List the owner's AskFred conversation threads (title, meeting, date), without the messages. Filter by transcript\_id.
- `fireflies_get_askfred_thread`: Get an AskFred thread. Return one AskFred thread with its questions and AI answers, one page of messages at a time: follow next\_message\_offset until it is null. The answers are AI-generated text.
- `fireflies_get_live_action_items`: Get live action items. Return the action items of a meeting that is live or just ended: the assignee name and the item text.

### Changes data (1)

- `fireflies_update_meeting_title`: Rename a meeting. Change the title of one meeting transcript. Needs team admin rights in Fireflies. Titles are 5 to 256 characters. Replaces the current title.

### Your UsefulAPI plan (4)

- `fireflies_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `fireflies_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Fireflies tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `fireflies_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Fireflies (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `fireflies_cancel_subscription`: Cancel the paid plan. Cancel every paid Fireflies subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run fireflies\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Fireflies in Claude or ChatGPT?

Find a meeting and read its summary. Read action items of a live meeting. Review AskFred answers about a meeting. Rename a meeting. Check team meeting analytics. See [what you can do](https://usefulapi.io/fireflies/#uses) for the details.

### Is this an official Fireflies product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Fireflies. The server calls the Fireflies API with your own Fireflies access, so it sees only the data that your account can see.

### How do I connect Fireflies to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Fireflies by UsefulAPI** and the URL `https://fireflies.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Fireflies API key**. Then turn on **Fireflies by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http fireflies https://fireflies.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/fireflies/#connect).

### How do I connect Fireflies to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Fireflies by UsefulAPI** and the URL `https://fireflies.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Fireflies API key**. Then install **Fireflies by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Fireflies MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Fireflies API key**. See [Before you connect](https://usefulapi.io/fireflies/#setup) for where to find it.

### Do I put my Fireflies key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Fireflies API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Fireflies credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Fireflies API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Fireflies.

### Can the AI change my Fireflies data?

Yes, if you approve it. 1 of the 16 Fireflies tools can create or change data. The other 15 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`fireflies_usage_status` is free). They do not change the limits of the Fireflies API, which still apply. Each subscription covers this Fireflies server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `fireflies_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `fireflies_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `fireflies_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Fireflies tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `fireflies_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Fireflies MCP server page](https://usefulapi.io/fireflies/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
