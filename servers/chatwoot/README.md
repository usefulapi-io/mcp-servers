# Chatwoot MCP server

> Read conversations and contacts; add replies or notes, set status and assign in Chatwoot. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Chatwoot).

- Server URL: https://chatwoot.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/chatwoot/

## Connect Chatwoot to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Chatwoot by UsefulAPI, URL https://chatwoot.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Chatwoot%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fchatwoot.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http chatwoot https://chatwoot.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install chatwoot@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Chatwoot by UsefulAPI' https://chatwoot.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add chatwoot --url https://chatwoot.usefulapi.io/mcp`, then `codex mcp login chatwoot`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Chatwoot by UsefulAPI, URL https://chatwoot.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Chatwoot by UsefulAPI, URL https://chatwoot.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://chatwoot.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Chatwoot access token** and **Account ID**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find the token in Chatwoot → **Profile Settings** (Access Token). The account ID is the number after `/app/accounts/` in your Chatwoot URL. Your token is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which conversations are open and not assigned to anyone right now?
- Show the messages in the conversation with the customer who wrote about billing.
- Assign conversation 1234 to the support team.
- Set the priority of conversation 1234 to urgent.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Chatwoot server only.

## Tools (26)

### Read only (17)

- `chatwoot_get_account`: Get account. Get the configured Chatwoot account: name, locale, features and plan.
- `chatwoot_list_conversations`: List conversations. List conversations, 25 per page (Chatwoot's fixed page size), filtered by status, assignee, inbox, team, labels or a text query. By default each conversation is one compact row (contact, assignee, team, labels, dates and a 300-character preview of the last message), so email conversations fit; detail: full returns Chatwoot's complete reply.
- `chatwoot_get_conversation_counts`: Get conversation counts. Get the open, unassigned and total conversation counts for a status, inbox or team.
- `chatwoot_search_messages`: Search messages. Find recent messages that contain a text, in every inbox this Chatwoot user can open, newest first, 15 per page (Chatwoot's fixed page size). Each row gives the conversation id, sender, date, a preview of the message and its email subject if the message has one. The preview starts near the search text when the message contains exactly that text. On some plans Chatwoot also matches other word forms, the email subject or an audio transcript; then the preview is the start of the message. Chatwoot searches only recent messages (90 days by default). Chatwoot API: GET .../search/messages (the search of the Chatwoot app).
- `chatwoot_get_conversation`: Get conversation. Get one conversation with its status, priority, assignee, team, labels and contact. Chatwoot API: GET .../conversations/{conversation\_id}.
- `chatwoot_list_messages`: List messages. List the messages of one conversation, oldest first. If result\_page.next\_cursor is present, use result\_cursor to retrieve the rest of the same Chatwoot page. Very large messages can return result\_fragment strings to concatenate before parsing.
- `chatwoot_list_contacts`: List contacts. List resolved contacts (those with an email, phone number or identifier), 15 per page. Chatwoot API: GET .../contacts.
- `chatwoot_search_contacts`: Search contacts. Search resolved contacts by a text key (name, email or phone). Chatwoot API: GET .../contacts/search.
- `chatwoot_get_contact`: Get contact. Get one contact with its attributes, labels and custom attributes. Chatwoot API: GET .../contacts/{id}.
- `chatwoot_list_contact_conversations`: List contact conversations. List all conversations of one contact, as compact rows by default (detail: full returns Chatwoot's complete reply). Chatwoot API: GET .../contacts/{id}/conversations.
- `chatwoot_list_csat_responses`: List CSAT survey responses. List customer satisfaction (CSAT) survey responses, newest first, 25 per page: rating 1-5, the customer's feedback comment, conversation id, contact, assigned agent and date. Filter by a date range, agents, inbox, team and ratings. Only account administrators can read CSAT. Chatwoot API: GET .../csat\_survey\_responses (the endpoint of the Chatwoot CSAT report).
- `chatwoot_get_csat_summary`: Get CSAT summary. Totals of customer satisfaction (CSAT) survey responses for the same filters as chatwoot\_list\_csat\_responses: number of responses, count per rating 1-5, average rating and the percentage of ratings 4-5, plus surveys sent and the response rate (only without an agent, inbox, team or rating filter, because Chatwoot counts sent surveys for the whole account). Only account administrators can read CSAT. Chatwoot API: GET .../csat\_survey\_responses/metrics. Report: on the Free plan each list shows only its first 5 rows; Pro, Pro+ and Max show every row.
- `chatwoot_list_labels`: List labels. List all labels of the account. Chatwoot API: GET .../labels.
- `chatwoot_list_inboxes`: List inboxes. List the inboxes (channels) of the account. Chatwoot API: GET .../inboxes.
- `chatwoot_list_agents`: List agents. List the agents of the account with their roles. Chatwoot API: GET .../agents.
- `chatwoot_list_teams`: List teams. List the teams of the account. Chatwoot API: GET .../teams.
- `chatwoot_list_canned_responses`: List canned responses. List the saved reply templates (canned responses) of the account. Chatwoot API: GET .../canned\_responses.

### Changes data (5)

- `chatwoot_send_message`: Send message or private note. Add a message to a conversation. Default: a private note that the customer never sees. Set private to false to send a reply that the customer receives by email or chat. Chatwoot API: POST .../conversations/{conversation\_id}/messages.
- `chatwoot_set_conversation_status`: Set conversation status. Set a conversation to open, resolved, pending or snoozed. For snoozed, snoozed\_until is a Unix time in seconds (optional). Chatwoot API: POST .../conversations/{conversation\_id}/toggle\_status.
- `chatwoot_set_conversation_labels`: Set conversation labels. Replace all labels on one conversation. Read its current labels first, then confirm the complete label list with the user. An empty list clears all labels.
- `chatwoot_set_conversation_priority`: Set conversation priority. Set a conversation priority: urgent, high, medium, low, or none (clears it). Chatwoot API: PATCH .../conversations/{conversation\_id}.
- `chatwoot_assign_conversation`: Assign conversation. Assign a conversation to an agent (assignee\_id) or to a team (team\_id). Give exactly one. Chatwoot API: POST .../conversations/{conversation\_id}/assignments.

### Your UsefulAPI plan (4)

- `chatwoot_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `chatwoot_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Chatwoot tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `chatwoot_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Chatwoot (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `chatwoot_cancel_subscription`: Cancel the paid plan. Cancel every paid Chatwoot subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run chatwoot\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Chatwoot in Claude or ChatGPT?

See the conversations that need an agent. Read a conversation before you reply. Look up a customer and their past conversations. Reply to a customer or add a private note. Assign a conversation to an agent or team. Set the status and priority of a conversation. See [what you can do](https://usefulapi.io/chatwoot/#uses) for the details.

### Is this an official Chatwoot product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Chatwoot. The server calls the Chatwoot API with your own Chatwoot access, so it sees only the data that your account can see.

### How do I connect Chatwoot to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Chatwoot by UsefulAPI** and the URL `https://chatwoot.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Chatwoot access token** and **Account ID**. Then turn on **Chatwoot by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http chatwoot https://chatwoot.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/chatwoot/#connect).

### How do I connect Chatwoot to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Chatwoot by UsefulAPI** and the URL `https://chatwoot.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Chatwoot access token** and **Account ID**. Then install **Chatwoot by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Chatwoot MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Chatwoot access token** and **Account ID**. See [Before you connect](https://usefulapi.io/chatwoot/#setup) for where to find them.

### Do I put my Chatwoot key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Chatwoot access token** and **Account ID**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Chatwoot credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Chatwoot API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Chatwoot.

### Can the AI change my Chatwoot data?

Yes, if you approve it. 5 of the 22 Chatwoot tools can create or change data. The other 17 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`chatwoot_usage_status` is free). They do not change the limits of the Chatwoot API, which still apply. Each subscription covers this Chatwoot server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `chatwoot_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `chatwoot_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `chatwoot_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Chatwoot tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `chatwoot_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Chatwoot MCP server page](https://usefulapi.io/chatwoot/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
