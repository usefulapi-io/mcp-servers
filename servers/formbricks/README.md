# Formbricks MCP server

> Read survey responses and manage contacts, webhooks, teams and organisation users. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Formbricks).

- Server URL: https://formbricks.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/formbricks/

## Connect Formbricks to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Formbricks by UsefulAPI, URL https://formbricks.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Formbricks%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fformbricks.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http formbricks https://formbricks.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install formbricks@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Formbricks by UsefulAPI' https://formbricks.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add formbricks --url https://formbricks.usefulapi.io/mcp`, then `codex mcp login formbricks`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Formbricks by UsefulAPI, URL https://formbricks.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Formbricks by UsefulAPI, URL https://formbricks.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://formbricks.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Formbricks API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create one in Formbricks → **Settings → API Keys**. Your token is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- How many survey responses did we get in the last 7 days?
- Show the answers from the most recent survey response we received.
- Which of our surveys have a webhook set up, and where does it point?
- What contact attributes do we store about each of our contacts?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr, 100,000 tool calls / month
- Max: $95/mo · $950/yr, 1,000,000 tool calls / month

Each paid plan covers this Formbricks server only.

## Tools (21)

### Read only (13)

- `formbricks_health`: Check API health. Check that the Formbricks API is reachable.
- `formbricks_whoami`: Identify the configured key. Return the project and environment the configured x-api-key belongs to — the fastest way to find the workspace and environment ids the other tools need.
- `formbricks_list_responses`: List survey responses. List survey responses, optionally narrowed to one survey, one contact or a date window. This is the main read: the answers people gave.
- `formbricks_get_response`: Get one response. Fetch a single survey response with its answers, metadata and completion state.
- `formbricks_list_webhooks`: List webhooks. List the webhooks configured to fire on survey events, optionally filtered to specific surveys.
- `formbricks_get_webhook`: Get one webhook. Fetch a single webhook with its URL, triggers and bound surveys.
- `formbricks_list_contact_attribute_keys`: List contact attribute keys. List the contact attribute keys defined in an environment — the schema of what you know about a contact.
- `formbricks_get_contact_attribute_key`: Get one contact attribute key. Fetch a single contact attribute key.
- `formbricks_get_survey_contact_link`: Get a personal survey link for a contact. Get the personalised survey URL for one contact — the link you send so their response is attributed to them.
- `formbricks_get_survey_segment_links`: Get personal survey links for a segment. Get personalised survey URLs for every contact in a segment — how you run a targeted send.
- `formbricks_list_teams`: List teams. List the teams in an organisation.
- `formbricks_list_organization_users`: List organisation users. List the users in an organisation, optionally looked up by id or email.
- `formbricks_list_roles`: List roles. List the roles that can be assigned to organisation users.

### Changes data (4)

- `formbricks_create_webhook`: Create a webhook. Register a webhook that fires on survey events.
- `formbricks_delete_webhook`: Delete a webhook. Remove a webhook.
- `formbricks_create_contact`: Create a contact. Create a contact in a workspace from a set of attributes, e.g. email and userId.
- `formbricks_delete_response`: Delete a response. Delete one survey response. Irreversible — use it to honour a data-deletion request.

### Your UsefulAPI plan (4)

- `formbricks_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `formbricks_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Formbricks tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `formbricks_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Formbricks (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `formbricks_cancel_subscription`: Cancel the paid plan. Cancel every paid Formbricks subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run formbricks\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Formbricks in Claude or ChatGPT?

Summarize the answers to a survey. Check which webhooks are set up. Create or remove a webhook. Get personal survey links to send. Check contact attributes or add a contact. Delete a response for a data-deletion request. See [what you can do](https://usefulapi.io/formbricks/#uses) for the details.

### Is this an official Formbricks product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Formbricks. The server calls the Formbricks API with your own Formbricks access, so it sees only the data that your account can see.

### How do I connect Formbricks to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Formbricks by UsefulAPI** and the URL `https://formbricks.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Formbricks API key**. Then turn on **Formbricks by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http formbricks https://formbricks.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/formbricks/#connect).

### How do I connect Formbricks to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Formbricks by UsefulAPI** and the URL `https://formbricks.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Formbricks API key**. Then install **Formbricks by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Formbricks MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Formbricks API key**. See [Before you connect](https://usefulapi.io/formbricks/#setup) for where to find it.

### Do I put my Formbricks key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Formbricks API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Formbricks credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Formbricks API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Formbricks.

### Can the AI change my Formbricks data?

Yes, if you approve it. 4 of the 17 Formbricks tools can create or change data. The other 13 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`formbricks_usage_status` is free). They do not change the limits of the Formbricks API, which still apply. Each subscription covers this Formbricks server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `formbricks_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `formbricks_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `formbricks_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Formbricks tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `formbricks_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Formbricks MCP server page](https://usefulapi.io/formbricks/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
