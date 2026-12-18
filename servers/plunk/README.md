# Plunk MCP server

> Manage contacts, templates and campaigns, read segments, and send email in Plunk. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Plunk).

- Server URL: https://plunk.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/plunk/

## Connect Plunk to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Plunk by UsefulAPI, URL https://plunk.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Plunk%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fplunk.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http plunk https://plunk.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install plunk@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Plunk by UsefulAPI' https://plunk.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add plunk --url https://plunk.usefulapi.io/mcp`, then `codex mcp login plunk`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Plunk by UsefulAPI, URL https://plunk.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Plunk by UsefulAPI, URL https://plunk.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://plunk.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Plunk secret API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in Plunk → **Settings → API Keys**. Use the secret key, not the public key (`pk_…`). Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- How many contacts have unsubscribed, and who joined this week?
- Send a password-reset email to ana@example.com using our reset template.
- Show the status of the last five campaigns and which ones are still scheduled.
- Find the contact with this address and add a plan=pro field to it.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Plunk server only.

## Tools (17)

### Read only (6)

- `plunk_list_contacts`: List contacts. List contacts in the project, newest first by default. Filter by email substring or subscription state. Returns a `cursor` when `hasMore` is true.
- `plunk_get_contact`: Get a contact. Get one contact by id: email, subscription state, custom data and timestamps.
- `plunk_list_templates`: List templates. List email templates with their subject, sender and type. Use a template id with plunk\_send\_email.
- `plunk_list_campaigns`: List campaigns. List broadcast campaigns with their status (DRAFT, SCHEDULED, SENDING, SENT, CANCELLED).
- `plunk_list_segments`: List segments. List contact segments (dynamic or static groups of contacts). Use a segment id as a campaign audience.
- `plunk_get_email`: Get an email. Get one sent, scheduled or cancelled email by id: status (for example SENT, DELIVERED, OPENED), source type, recipient and timestamps.

### Changes data (7)

- `plunk_create_contact`: Create or update a contact. Create a contact, or update it when the email already exists (upsert by email). Sets subscription state and custom data.
- `plunk_update_contact`: Update a contact. Change a contact's email, subscription state or custom data. Only the fields you pass change.
- `plunk_delete_contact`: Delete a contact. Delete one contact by id. This removes the contact from the project and cannot be undone by this server.
- `plunk_create_template`: Create a template. Create a reusable email template with an HTML body and a sender address. Creating it sends nothing.
- `plunk_create_campaign`: Create a campaign (draft). Create a broadcast campaign as a draft. It sends nothing until plunk\_send\_campaign runs. Audience: ALL contacts or one SEGMENT (give segmentId).
- `plunk_send_campaign`: Send or schedule a campaign. Send a campaign to its audience now, or at `scheduledFor` (ISO 8601). Real recipients receive the email; a sent campaign cannot be recalled.
- `plunk_send_email`: Send a transactional email. Send one transactional email now to one or more recipients. Give `subject` and `body`, or a `template` id. Pass `from` if Plunk rejects a send without a sender. Recipients receive real email; unknown recipients are created as contacts.

### Your UsefulAPI plan (4)

- `plunk_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `plunk_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Plunk tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `plunk_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Plunk (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `plunk_cancel_subscription`: Cancel the paid plan. Cancel every paid Plunk subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run plunk\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Plunk in Claude or ChatGPT?

Check campaign status and sent emails. Find a contact and its subscription state. Add or update contacts with custom data. Draft a campaign and send it. Send a transactional email from a template. See [what you can do](https://usefulapi.io/plunk/#uses) for the details.

### Is this an official Plunk product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Plunk. The server calls the Plunk API with your own Plunk access, so it sees only the data that your account can see.

### How do I connect Plunk to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Plunk by UsefulAPI** and the URL `https://plunk.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Plunk secret API key**. Then turn on **Plunk by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http plunk https://plunk.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/plunk/#connect).

### How do I connect Plunk to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Plunk by UsefulAPI** and the URL `https://plunk.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Plunk secret API key**. Then install **Plunk by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Plunk MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Plunk secret API key**. See [Before you connect](https://usefulapi.io/plunk/#setup) for where to find it.

### Do I put my Plunk key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Plunk secret API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Plunk credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Plunk API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Plunk.

### Can the AI change my Plunk data?

Yes, if you approve it. 7 of the 13 Plunk tools can create or change data. The other 6 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`plunk_usage_status` is free). They do not change the limits of the Plunk API, which still apply. Each subscription covers this Plunk server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `plunk_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `plunk_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `plunk_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Plunk tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `plunk_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Plunk MCP server page](https://usefulapi.io/plunk/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
