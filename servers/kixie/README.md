# Kixie MCP server

> Check agent status, make calls, send SMS and feed queues and powerlists in Kixie. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Kixie).

- Server URL: https://kixie.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/kixie/

## Connect Kixie to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Kixie by UsefulAPI, URL https://kixie.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Kixie%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fkixie.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http kixie https://kixie.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install kixie@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Kixie by UsefulAPI' https://kixie.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add kixie --url https://kixie.usefulapi.io/mcp`, then `codex mcp login kixie`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Kixie by UsefulAPI, URL https://kixie.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Kixie by UsefulAPI, URL https://kixie.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://kixie.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Kixie API key** and **Kixie Business ID**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Both are on Kixie → **Manage → Account Settings → Edit All → Integrations** (admin only). Kixie support must activate the key first, and the API needs the **Professional** billing tier or above. The key authenticates the whole account, so keep it private.

## Example requests

- Call Jo from our sales team and connect her to this lead's number.
- Which of our agents are logged in and free right now?
- Send the team SMS to this customer from our main team number.
- Add these three leads to the June outreach powerlist.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Kixie server only.

## Tools (14)

### Read only (2)

- `kixie_agent_status`: Get agent status. Check whether a Kixie agent is logged in (registered) and whether they are on a live call. An offline agent returns success false with registered 0; that is a valid answer, not an error.
- `kixie_list_webhooks`: List webhooks. List the event webhooks configured for this Kixie account (calls, SMS, dispositions, voicemail).

### Changes data (8)

- `kixie_make_call`: Make a call. Start an outbound call. Kixie rings the agent first, then dials the target number once the agent answers. This places a real, billed call. Kixie Make a Call API: eventname call.
- `kixie_send_sms`: Send an SMS. Send one SMS from the agent's Kixie number to a phone number. The message is delivered and billed. Kixie Send SMS API: eventname sms.
- `kixie_send_team_sms`: Send a team SMS. Send a first Team SMS to a customer from a Kixie team number. Needs the Team SMS id from the Kixie dashboard (Manage \> Numbers) and the Team SMS API enabled by Kixie support. Kixie Team SMS API: eventname bizsms.
- `kixie_send_to_queue`: Send to queue. Ring an agent, then dial a contact from a Kixie queue. Queue ids are in the Kixie dashboard (Manage \> Inbound \> Queues). Kixie Send to Queue API: eventname queue.
- `kixie_remove_from_queue`: Remove from queue. Remove one phone number from a Kixie queue. Kixie Remove From Queue API: eventname queue, action remove.
- `kixie_flush_queue`: Flush queue. Remove ALL numbers from one Kixie queue for one user. This cannot be undone from this tool. Kixie Flush Queue API: POST /app/legacy/flushUserQueue, call flushUserQueue.
- `kixie_add_to_powerlist`: Add to powerlist. Add a contact to a Kixie powerlist (a dialing list). duplicate\_handling sets what happens when the number already exists; the Kixie example uses overwrite. Kixie Add to Powerlist API: eventname updatepowerlist.
- `kixie_remove_from_powerlist`: Remove from powerlist. Remove one or more phone numbers from one Kixie powerlist. Kixie Remove From Powerlist API: eventname removefrompowerlist.

### Your UsefulAPI plan (4)

- `kixie_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `kixie_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Kixie tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `kixie_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Kixie (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `kixie_cancel_subscription`: Cancel the paid plan. Cancel every paid Kixie subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run kixie\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Kixie in Claude or ChatGPT?

Check whether an agent is logged in and on a call. Review the event webhooks on the account. Start a call through an agent. Send an SMS or a first team SMS to a customer. Feed a queue or a powerlist with leads. See [what you can do](https://usefulapi.io/kixie/#uses) for the details.

### Is this an official Kixie product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Kixie. The server calls the Kixie API with your own Kixie access, so it sees only the data that your account can see.

### How do I connect Kixie to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Kixie by UsefulAPI** and the URL `https://kixie.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Kixie API key** and **Kixie Business ID**. Then turn on **Kixie by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http kixie https://kixie.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/kixie/#connect).

### How do I connect Kixie to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Kixie by UsefulAPI** and the URL `https://kixie.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Kixie API key** and **Kixie Business ID**. Then install **Kixie by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Kixie MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Kixie API key** and **Kixie Business ID**. See [Before you connect](https://usefulapi.io/kixie/#setup) for where to find them.

### Do I put my Kixie key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Kixie API key** and **Kixie Business ID**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Kixie credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Kixie API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Kixie.

### Can the AI change my Kixie data?

Yes, if you approve it. 8 of the 10 Kixie tools can create or change data. The other 2 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`kixie_usage_status` is free). They do not change the limits of the Kixie API, which still apply. Each subscription covers this Kixie server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `kixie_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `kixie_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `kixie_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Kixie tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `kixie_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Kixie MCP server page](https://usefulapi.io/kixie/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
