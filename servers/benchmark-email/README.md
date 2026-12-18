# Benchmark Email MCP server

> Manage Benchmark Email lists and contacts, and read campaign reports: opens, clicks, bounces. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Benchmark Email).

- Server URL: https://benchmark-email.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/benchmark-email/

## Connect Benchmark Email to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Benchmark Email by UsefulAPI, URL https://benchmark-email.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Benchmark%20Email%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fbenchmark-email.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http benchmark-email https://benchmark-email.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install benchmark-email@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Benchmark Email by UsefulAPI' https://benchmark-email.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add benchmark-email --url https://benchmark-email.usefulapi.io/mcp`, then `codex mcp login benchmark-email`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Benchmark Email by UsefulAPI, URL https://benchmark-email.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Benchmark Email by UsefulAPI, URL https://benchmark-email.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://benchmark-email.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Benchmark Email API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in Benchmark Email under **Integrations** ([ui.benchmarkemail.com/Integrate](https://ui.benchmarkemail.com/Integrate#AP)) in the **API** tab. Any account type, including the free plan, has an API token. The token acts as the account owner; it is used only to call the Benchmark Email API on your behalf and is never shown to anyone.

## Example requests

- How many contacts do I have on each email list?
- How did my last email campaign do for opens and clicks?
- Which email addresses bounced on my latest campaign?
- Add jane.smith@example.com to my Newsletter list.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Benchmark Email server only.

## Tools (29)

### Read only (21)

- `benchmark_get_account`: Get account. The Benchmark Email account this token belongs to: client id, name, company, email, status, plan products, contact count and emails sent.
- `benchmark_get_plan`: Get plan and usage. The account's email plan, add-ons and contact usage (active, account and total contacts, percent used).
- `benchmark_get_settings`: Get account settings. Default sender settings: from name and email, signature, footer, time zone, language and company address. The API token in the reply is removed.
- `benchmark_list_lists`: List contact lists. List contact lists with id, name, description, contact count and dates. Use the ids with the contact tools.
- `benchmark_get_list`: Get contact list. One contact list: name, description, active contact count and its custom field names (Field1Name ...).
- `benchmark_get_list_fields`: Get contact list fields. The column names of a contact list (email, firstname, lastname and the custom fields).
- `benchmark_list_segments`: List segments. List the saved segments (filtered subsets of lists) with id and name.
- `benchmark_list_contacts`: List contacts in a list. List the contacts of one list with email, name, dates and id. Filter by status (subscribed, unsubscribed, hard\_bounced) or search a column.
- `benchmark_get_contact`: Get contact. One contact of a list with all its fields (Field1 ... Field24 hold the custom columns).
- `benchmark_search_contacts`: Search contacts by email. Find an email address across all lists: one row per list it is on, with the list name, contact id and master-unsubscribe flag.
- `benchmark_list_emails`: List emails (campaigns). List email campaigns with id, name, subject, type, status, dates and target lists.
- `benchmark_get_email`: Get email (campaign). One email campaign: subject, sender, target and excluded lists, dates and settings.
- `benchmark_list_email_reports`: List email report summaries. Report summaries of sent emails: sends, opens, clicks, bounces, unsubscribes and complaints per campaign.
- `benchmark_get_email_report`: Get email report. The report summary of one email: recipients, opens, clicks, bounces, unsubscribes, forwards, complaints and rates.
- `benchmark_get_email_opens`: Get email opens. Who opened an email: contact, email address, time and device.
- `benchmark_get_email_clicks`: Get email clicks. Who clicked a link in an email: contact, email address and time.
- `benchmark_get_email_bounces`: Get email bounces. Which addresses bounced for an email: contact, email address, time and bounce type.
- `benchmark_get_email_unsubscribes`: Get email unsubscribes. Who unsubscribed after an email: contact, email address, time and reason, with a count per reason.
- `benchmark_list_signup_forms`: List signup forms. List signup forms with id, name, date and the lists they feed.
- `benchmark_get_signup_form`: Get signup form. One signup form with its settings and target lists.
- `benchmark_get_signup_form_link`: Get signup form link. The public link of a signup form.

### Changes data (4)

- `benchmark_create_list`: Create contact list. WRITE: create an empty contact list.
- `benchmark_add_contact`: Add contact to a list. WRITE: add one contact to a list (or update it if the email is already there, as the vendor decides). It does not send any email. Only add people who agreed to get email.
- `benchmark_update_contact`: Update contact. WRITE: change fields of one contact in one list. Only the fields you pass are sent.
- `benchmark_unsubscribe_contact`: Unsubscribe contact. WRITE: move a contact to the Do Not Contact (master unsubscribe) list, so no campaign reaches it again. The API has no undo for this.

### Your UsefulAPI plan (4)

- `benchmark_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `benchmark_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Benchmark Email tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `benchmark_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Benchmark Email (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `benchmark_cancel_subscription`: Cancel the paid plan. Cancel every paid Benchmark Email subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run benchmark\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Benchmark Email in Claude or ChatGPT?

Check how a campaign did. Review opens, clicks, bounces and unsubscribes. Count list contacts and check account usage. Look up an email address or add a contact. Update or unsubscribe a contact. See [what you can do](https://usefulapi.io/benchmark-email/#uses) for the details.

### Is this an official Benchmark Email product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Benchmark Email. The server calls the Benchmark Email API with your own Benchmark Email access, so it sees only the data that your account can see.

### How do I connect Benchmark Email to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Benchmark Email by UsefulAPI** and the URL `https://benchmark-email.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Benchmark Email API token**. Then turn on **Benchmark Email by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http benchmark-email https://benchmark-email.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/benchmark-email/#connect).

### How do I connect Benchmark Email to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Benchmark Email by UsefulAPI** and the URL `https://benchmark-email.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Benchmark Email API token**. Then install **Benchmark Email by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Benchmark Email MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Benchmark Email API token**. See [Before you connect](https://usefulapi.io/benchmark-email/#setup) for where to find it.

### Do I put my Benchmark Email key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Benchmark Email API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Benchmark Email credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Benchmark Email API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Benchmark Email.

### Can the AI change my Benchmark Email data?

Yes, if you approve it. 4 of the 25 Benchmark Email tools can create or change data. The other 21 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`benchmark_usage_status` is free). They do not change the limits of the Benchmark Email API, which still apply. Each subscription covers this Benchmark Email server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `benchmark_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `benchmark_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `benchmark_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Benchmark Email tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `benchmark_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Benchmark Email MCP server page](https://usefulapi.io/benchmark-email/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
