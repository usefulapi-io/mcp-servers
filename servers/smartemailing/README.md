# SmartEmailing MCP server

> Read contact lists, contacts and e-mail results; create contact lists in SmartEmailing. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by SmartEmailing).

- Server URL: https://smartemailing.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/smartemailing/

## Connect SmartEmailing to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name SmartEmailing by UsefulAPI, URL https://smartemailing.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=SmartEmailing%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fsmartemailing.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http smartemailing https://smartemailing.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install smartemailing@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'SmartEmailing by UsefulAPI' https://smartemailing.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add smartemailing --url https://smartemailing.usefulapi.io/mcp`, then `codex mcp login smartemailing`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name SmartEmailing by UsefulAPI, URL https://smartemailing.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name SmartEmailing by UsefulAPI, URL https://smartemailing.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://smartemailing.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **SmartEmailing login e-mail** and **SmartEmailing API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the key in SmartEmailing under **API keys and integrations**. The key is used only to call the SmartEmailing API for you, and a private account id is derived from your login e-mail. Keys for third-party integrations need SmartEmailing's agreement (API terms).

## Example requests

- Which contact lists do we have and how many contacts are in each?
- Show the e-mail campaigns sent this month with their open and click totals.
- Find the contact with the address jane@example.com and list the custom fields she has.
- Create a new contact list called Spring webinar sign-ups.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this SmartEmailing server only.

## Tools (21)

### Read only (16)

- `smartemailing_account_info`: Get account info. Return basic information about the SmartEmailing account these credentials belong to. Good first call to confirm the connection.
- `smartemailing_list_contact_lists`: List contact lists. List contact lists (audiences) in the account with their names and settings.
- `smartemailing_get_contact_list`: Get contact list. Return one contact list by its ID.
- `smartemailing_list_contacts_in_list`: List contacts in a list. List the contacts that belong to one contact list.
- `smartemailing_list_contacts`: List contacts. List contacts across the account, with optional filters on e-mail, name, company, country and blacklist status.
- `smartemailing_get_contact`: Get contact. Return one contact by its e-mail address (or numeric contact ID). Set expand\_customfields to include custom field values.
- `smartemailing_list_custom_fields`: List custom fields. List the custom contact fields defined in the account.
- `smartemailing_get_custom_field`: Get custom field. Return one custom contact field by its ID.
- `smartemailing_list_emails`: List emails. List e-mail campaigns (email templates) in the account. The vendor caps the page size.
- `smartemailing_get_email`: Get email. Return one e-mail by its ID, including its HTML and text bodies when selected.
- `smartemailing_list_newsletters`: List newsletters. List newsletters (sent campaigns) with their settings.
- `smartemailing_get_email_performance`: Get email performance overview. Return delivery, open and click totals for sent e-mails, optionally grouped by time, domain or engagement level.
- `smartemailing_list_automations`: List automations. List marketing automations with their names and activation dates.
- `smartemailing_get_automation`: Get automation. Return one automation by its ID.
- `smartemailing_list_webhooks`: List webhooks. List webhooks that send account events to an external URL.
- `smartemailing_list_web_forms`: List web forms. List the sign-up web forms in the account.

### Changes data (1)

- `smartemailing_create_contact_list`: Create contact list. Create a new contact list with the given name. Creates a record in the account: it does not send any e-mail.

### Your UsefulAPI plan (4)

- `smartemailing_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `smartemailing_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the SmartEmailing tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `smartemailing_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for SmartEmailing (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `smartemailing_cancel_subscription`: Cancel the paid plan. Cancel every paid SmartEmailing subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run smartemailing\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with SmartEmailing in Claude or ChatGPT?

Count the contacts in each list. Review the results of recent e-mails. Look up a contact and its custom fields. Create a new contact list. Check the automations and sign-up forms. See [what you can do](https://usefulapi.io/smartemailing/#uses) for the details.

### Is this an official SmartEmailing product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by SmartEmailing. The server calls the SmartEmailing API with your own SmartEmailing access, so it sees only the data that your account can see.

### How do I connect SmartEmailing to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **SmartEmailing by UsefulAPI** and the URL `https://smartemailing.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **SmartEmailing login e-mail** and **SmartEmailing API key**. Then turn on **SmartEmailing by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http smartemailing https://smartemailing.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/smartemailing/#connect).

### How do I connect SmartEmailing to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **SmartEmailing by UsefulAPI** and the URL `https://smartemailing.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **SmartEmailing login e-mail** and **SmartEmailing API key**. Then install **SmartEmailing by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted SmartEmailing MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **SmartEmailing login e-mail** and **SmartEmailing API key**. See [Before you connect](https://usefulapi.io/smartemailing/#setup) for where to find them.

### Do I put my SmartEmailing key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **SmartEmailing login e-mail** and **SmartEmailing API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my SmartEmailing credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the SmartEmailing API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in SmartEmailing.

### Can the AI change my SmartEmailing data?

Yes, if you approve it. 1 of the 17 SmartEmailing tools can create or change data. The other 16 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`smartemailing_usage_status` is free). They do not change the limits of the SmartEmailing API, which still apply. Each subscription covers this SmartEmailing server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `smartemailing_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `smartemailing_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `smartemailing_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a SmartEmailing tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `smartemailing_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [SmartEmailing MCP server page](https://usefulapi.io/smartemailing/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
