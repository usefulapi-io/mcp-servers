# AiSensy MCP server

> Read AiSensy contacts, templates and campaigns; add contacts, send WhatsApp messages on approval. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by AiSensy).

- Server URL: https://aisensy.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/aisensy/

## Connect AiSensy to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name AiSensy by UsefulAPI, URL https://aisensy.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=AiSensy%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Faisensy.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http aisensy https://aisensy.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install aisensy@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'AiSensy by UsefulAPI' https://aisensy.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add aisensy --url https://aisensy.usefulapi.io/mcp`, then `codex mcp login aisensy`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name AiSensy by UsefulAPI, URL https://aisensy.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name AiSensy by UsefulAPI, URL https://aisensy.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://aisensy.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **AiSensy project id** and **Project API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

In AiSensy open **Developer → Developer Hub → Project API Keys**, create a key and copy it (it is shown once). The project id is the id in your dashboard address: `app.aisensy.com/projects/<project id>/dashboard`. Messages sent through this server use your AiSensy credit. The key is used only to call the AiSensy API on your behalf; it is never shown to anyone.

## Example requests

- Which of my WhatsApp templates are approved, and which were rejected?
- How did my Diwali campaign perform: delivered, read and failed counts?
- Find the contact with number 919876543210 and show their tags.
- Send the order-confirmation campaign to Priya (919876543210) with order number 1042.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this AiSensy server only.

## Tools (21)

### Read only (11)

- `aisensy_get_project`: Get project. The AiSensy project (WhatsApp account) this key belongs to: name, status, plan and renewal date, monthly active user quota and usage, credit balance (raw units as AiSensy reports them), WhatsApp number, display name status, quality rating and messaging tier.
- `aisensy_list_templates`: List WhatsApp templates. List the WhatsApp template messages of the project with name, language, status (PENDING, APPROVED, REJECTED), category, text and parameter count. Only APPROVED templates can be sent. Pages by record id: pass next\_after from the previous reply as `after`.
- `aisensy_get_template`: Get WhatsApp template. One WhatsApp template by id, with status, rejection reason, buttons and text.
- `aisensy_list_campaigns`: List campaigns. List campaigns (API campaigns, broadcasts or both) with name, type, status, audience size, submitted count, template and creation time. Pages with skip + limit. POST /project/{project\_id}/campaigns (a read: it only queries).
- `aisensy_list_api_campaigns`: List API campaigns. List the project's API campaigns (the campaigns messages can be sent through) with status and template. A campaign must be LIVE to send.
- `aisensy_get_api_campaign`: Get API campaign. One API campaign by id: status, template, parameters and counts.
- `aisensy_get_campaign_analytics`: Get campaign analytics. Daily delivery and credit-usage statistics of one campaign (sent, delivered, read, failed counts and message credit usage), optionally within a date range. POST /project/{project\_id}/campaign/analytics/{campaign\_id} (a read: it only queries).
- `aisensy_list_campaign_audience`: List campaign audience. Who a campaign was sent to, with name, number and sent/delivered/read times, optionally filtered by outcome (SENT, DELIVERED, READ, FAILED, REPLIED, CLICKED) and date range. Pages by cursor: pass next\_after from the previous reply as `after`.
- `aisensy_find_contact`: Find contact by phone number. Look up a contact by phone number: id, name, tags, attributes, opt-in/chat state and last activity. 404 means no such contact.
- `aisensy_get_contact`: Get contact. One contact by id: name, phone number, tags, attributes, chat state and last activity.
- `aisensy_get_message`: Get message. One WhatsApp message by id: status (SENT, DELIVERED, READ), sent/delivered/read times, sender, campaign, content and price.

### Changes data (6)

- `aisensy_create_api_campaign`: Create API campaign. WRITE: create an API campaign that binds a name to an APPROVED WhatsApp template. It sends nothing; messages go out only when aisensy\_send\_campaign\_message is called for it. Not idempotent: calling twice with the same name may create two campaigns or fail.
- `aisensy_create_contact`: Create contact. WRITE: add a contact (name and phone number with country code). AiSensy opts new contacts in to WhatsApp notifications automatically, so only add people who agreed to be messaged. A number that already exists returns a 409 conflict.
- `aisensy_update_contact`: Update contact. WRITE: change a contact's name, custom attributes, WhatsApp opt-in status or blocked status. Setting opted\_in=false stops campaign messages to that person; blocked=true blocks them. Only the fields you pass change.
- `aisensy_upsert_contacts`: Create or update contacts in bulk. WRITE (bulk): create or update up to 50 contacts by phone number in one call. Each row: phone\_number, and optionally name (needed to create a new contact), attributes and opted\_in. Without confirm=true it only PREVIEWS: it looks up every number and returns what would be created, updated (with the exact changes) or left unchanged. With confirm=true it looks each number up again and applies the rows one by one; a failed row does not stop the others, and every row reports its outcome (created, updated, unchanged, partial or failed). AiSensy ignores attribute names the project does not have: such fields come back in not\_applied and the row is partial. Re-running the same rows changes nothing. AiSensy opts NEW contacts in to WhatsApp notifications automatically (opted\_in=false on the row opts them out right after creation), so only add people who agreed to be messaged. Tags cannot be set here: the AiSensy Project API has no tag write for contacts. Uses GET/POST /project/{project\_id}/contact and PATCH /project/{project\_id}/contact/{contact\_id}.
- `aisensy_send_campaign_message`: Send campaign message. WRITE, SENDS A WHATSAPP MESSAGE TO A CUSTOMER AND SPENDS AISENSY CREDIT: send the template of a LIVE API campaign to one phone number (a new contact is created if the number is unknown). Not idempotent: every call sends again. template\_params must match the template's parameter count. Show the user the recipient and the template first and set confirm=true only after they approve.
- `aisensy_send_message`: Send WhatsApp message. WRITE, SENDS A WHATSAPP MESSAGE TO A CUSTOMER AND MAY SPEND AISENSY CREDIT: send either a free-text message (type=text; WhatsApp only delivers it inside the 24-hour window after the customer last wrote) or an approved template (type=template with template\_name, language\_code and body\_params). Not idempotent. Show the user the recipient and the text first and set confirm=true only after they approve.

### Your UsefulAPI plan (4)

- `aisensy_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `aisensy_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the AiSensy tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `aisensy_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for AiSensy (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `aisensy_cancel_subscription`: Cancel the paid plan. Cancel every paid AiSensy subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run aisensy\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with AiSensy in Claude or ChatGPT?

Check which WhatsApp templates are approved or rejected. Check how a campaign performed. See who got a campaign and what happened. Look up a contact by phone or read a message by id. Add or update a contact, or send a WhatsApp message. See [what you can do](https://usefulapi.io/aisensy/#uses) for the details.

### Is this an official AiSensy product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by AiSensy. The server calls the AiSensy API with your own AiSensy access, so it sees only the data that your account can see.

### How do I connect AiSensy to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **AiSensy by UsefulAPI** and the URL `https://aisensy.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **AiSensy project id** and **Project API key**. Then turn on **AiSensy by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http aisensy https://aisensy.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/aisensy/#connect).

### How do I connect AiSensy to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **AiSensy by UsefulAPI** and the URL `https://aisensy.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **AiSensy project id** and **Project API key**. Then install **AiSensy by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted AiSensy MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **AiSensy project id** and **Project API key**. See [Before you connect](https://usefulapi.io/aisensy/#setup) for where to find them.

### Do I put my AiSensy key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **AiSensy project id** and **Project API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my AiSensy credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the AiSensy API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in AiSensy.

### Can the AI change my AiSensy data?

Yes, if you approve it. 6 of the 17 AiSensy tools can create or change data. The other 11 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`aisensy_usage_status` is free). They do not change the limits of the AiSensy API, which still apply. Each subscription covers this AiSensy server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `aisensy_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `aisensy_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `aisensy_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a AiSensy tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `aisensy_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [AiSensy MCP server page](https://usefulapi.io/aisensy/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
