# Bird MCP server

> Read SMS, WhatsApp, email, contacts and audiences from your Bird workspace, plus safe CRM writes. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Bird).

- Server URL: https://bird.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/bird/

## Connect Bird to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Bird by UsefulAPI, URL https://bird.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Bird%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fbird.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http bird https://bird.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install bird@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Bird by UsefulAPI' https://bird.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add bird --url https://bird.usefulapi.io/mcp`, then `codex mcp login bird`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Bird by UsefulAPI, URL https://bird.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Bird by UsefulAPI, URL https://bird.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://bird.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Bird access key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in the Bird dashboard → **Settings → Access keys**. Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Show the last 20 text messages in our account with their delivery details.
- How many contacts are in our newsletter audience?
- List the text message templates we can use for customers.
- Add a contact named Jane Smith with the email jane@example.com.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr, 100,000 tool calls / month
- Max: $95/mo · $950/yr, 1,000,000 tool calls / month

Each paid plan covers this Bird server only.

## Tools (20)

### Read only (14)

- `bird_list_contacts`: List contacts. List contacts (CRM records) in the workspace, newest first, as a cursor page.
- `bird_get_contact`: Get a contact. Fetch a single contact by id.
- `bird_list_contact_properties`: List contact properties. List the custom contact-property definitions (schema) for the workspace.
- `bird_list_audiences`: List audiences. List audiences (contact lists) in the workspace, newest first, as a cursor page.
- `bird_get_audience`: Get an audience. Fetch a single audience by id.
- `bird_list_audience_contacts`: List an audience's contacts. List the contacts that belong to a static audience, as a cursor page.
- `bird_list_sms_messages`: List SMS messages. List SMS messages (inbound + outbound) for the workspace, newest first, as a cursor page.
- `bird_get_sms_message`: Get an SMS message. Fetch a single SMS message by id.
- `bird_list_sms_templates`: List SMS templates. List the SMS templates available to the workspace (Bird built-ins + your own).
- `bird_list_whatsapp_messages`: List WhatsApp messages. List WhatsApp messages (inbound + outbound) for the workspace, newest first, as a cursor page.
- `bird_get_whatsapp_message`: Get a WhatsApp message. Fetch a single WhatsApp message by id.
- `bird_list_whatsapp_templates`: List WhatsApp templates. List the WhatsApp message templates available to the workspace.
- `bird_list_email_messages`: List email messages. List email messages sent from the workspace, newest first, as a cursor page.
- `bird_get_email_message`: Get an email message. Fetch a single email message by id.

### Changes data (2)

- `bird_create_contact`: Create a contact. Creates a contact (CRM record) in Bird — additive, sends no message. Contacts are unique by email.
- `bird_create_audience`: Create an audience. Creates an audience (contact list) in Bird — additive, sends no message. Static audiences start empty.

### Your UsefulAPI plan (4)

- `bird_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `bird_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Bird tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `bird_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Bird (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `bird_cancel_subscription`: Cancel the paid plan. Cancel every paid Bird subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run bird\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Bird in Claude or ChatGPT?

Check recent SMS and WhatsApp messages. Review sent emails. Look through audiences and the contacts in them. Find message templates to reuse. Look up contacts, add a contact or create an audience. See [what you can do](https://usefulapi.io/bird/#uses) for the details.

### Is this an official Bird product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Bird. The server calls the Bird API with your own Bird access, so it sees only the data that your account can see.

### How do I connect Bird to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Bird by UsefulAPI** and the URL `https://bird.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Bird access key**. Then turn on **Bird by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http bird https://bird.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/bird/#connect).

### How do I connect Bird to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Bird by UsefulAPI** and the URL `https://bird.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Bird access key**. Then install **Bird by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Bird MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Bird access key**. See [Before you connect](https://usefulapi.io/bird/#setup) for where to find it.

### Do I put my Bird key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Bird access key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Bird credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Bird API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Bird.

### Can the AI change my Bird data?

Yes, if you approve it. 2 of the 16 Bird tools can create or change data. The other 14 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`bird_usage_status` is free). They do not change the limits of the Bird API, which still apply. Each subscription covers this Bird server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `bird_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `bird_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `bird_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Bird tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `bird_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Bird MCP server page](https://usefulapi.io/bird/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
