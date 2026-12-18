# Enginemailer MCP server

> Read Enginemailer subscribers, lists and campaigns; add subscribers, create and send campaigns. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Enginemailer).

- Server URL: https://enginemailer.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/enginemailer/

## Connect Enginemailer to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Enginemailer by UsefulAPI, URL https://enginemailer.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Enginemailer%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fenginemailer.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http enginemailer https://enginemailer.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install enginemailer@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Enginemailer by UsefulAPI' https://enginemailer.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add enginemailer --url https://enginemailer.usefulapi.io/mcp`, then `codex mcp login enginemailer`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Enginemailer by UsefulAPI, URL https://enginemailer.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Enginemailer by UsefulAPI, URL https://enginemailer.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://enginemailer.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Enginemailer API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

In Enginemailer open **Manage account → API Keys** and copy a key (you can create a separate key for this connection and revoke it any time). The key acts on your whole account, including sending email, so use it only with an assistant you trust. The Campaign tools need a paid Enginemailer plan. Your key is used only to call the Enginemailer API on your behalf; it is never shown to anyone.

## Example requests

- Look up the subscriber jane@example.com and show her custom fields and lists.
- Add john@example.com to my Newsletter list with the source 'Signup from website'.
- How did my last delivered campaign perform: opens, clicks, bounces?
- Export the transactional email report for the last 30 days and give me the download link.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Enginemailer server only.

## Tools (21)

### Read only (8)

- `enginemailer_get_subscriber`: Get subscriber. One subscriber by email: id, status and all custom field values.
- `enginemailer_list_subscriber_categories`: List subscriber categories. The subscriber category tree: each category with its subcategories (ids, names). Use the subcategory ids when adding or updating subscribers and when assigning campaign recipients.
- `enginemailer_list_custom_fields`: List custom fields. The subscriber custom field definitions (key, name, type). Use the keys when adding or updating subscribers.
- `enginemailer_list_campaigns`: List undelivered campaigns. List campaigns that have NOT been delivered yet (drafts and scheduled ones): id, name, subject, sender and schedule. Delivered campaigns are not listed by the API; use enginemailer\_get\_campaign\_stats with a known id. Needs a paid account.
- `enginemailer_get_campaign_stats`: Get campaign delivery stats. Delivery results of a DELIVERED campaign: emails sent, delivered, bounces, opens, unique opens, clicks, unique clicks, unsubscribes, spam complaints. Needs a paid account.
- `enginemailer_list_campaign_categories`: List campaign categories. The categories that campaign recipients can be filtered by (id, name, description). Needs a paid account.
- `enginemailer_list_campaign_subcategories`: List campaign subcategories. The subcategories of one campaign category (id, name, description); use these ids in enginemailer\_assign\_campaign\_recipients. Needs a paid account.
- `enginemailer_check_transactional_report_export`: Check transactional report export. Status of a report export (Processing or Complete); when complete it includes the CSV download URL. POST /RESTAPI/V2/Submission/Report/CheckExport (read-only).

### Changes data (9)

- `enginemailer_add_subscriber`: Add subscriber. WRITE: add a subscriber to the account (optionally into subcategories, with custom field values). Only add people who consented to marketing email. Free accounts may insert 50 subscribers a day, paid accounts 10,000.
- `enginemailer_update_subscriber`: Update subscriber. WRITE: change an existing subscriber's subcategories and/or custom fields. subcategories\_mode: append (default), remove (drop the given subcategories) or replace (the given list becomes the full list). custom\_fields\_mode: update\_given (change only the given fields) or replace\_all (default; fields not given are cleared).
- `enginemailer_unsubscribe_subscriber`: Unsubscribe subscriber. WRITE: unsubscribe a subscriber so they no longer receive campaigns. Reversing it needs the subscriber to opt in again in Enginemailer.
- `enginemailer_save_subscriber_category`: Create or update subscriber category. WRITE: create a subscriber category (category\_id 0) or update one (its id), with subcategories (subcategory\_id 0 creates one). Names and descriptions max 128 characters.
- `enginemailer_create_campaign`: Create campaign (draft). WRITE: create a campaign DRAFT. Nothing is sent: assign recipients with enginemailer\_assign\_campaign\_recipients, then send with enginemailer\_send\_campaign. The sender domain must be verified in Enginemailer; max 200 campaigns per account. Needs a paid account.
- `enginemailer_assign_campaign_recipients`: Assign campaign recipients. WRITE: set who a campaign will go to: all subscribers, or the subscribers in the given subcategory ids (match\_type any = OR, all = AND). Does not send anything. Needs a paid account.
- `enginemailer_send_campaign`: Send campaign NOW. WRITE, SENDS EMAIL TO CUSTOMERS NOW and cannot be undone: delivers the campaign to its assigned recipients immediately. The campaign needs at least one recipient and must not be scheduled or already delivered. Show the user the campaign and its audience and get their go-ahead first; set confirm to true only then. Needs a paid account.
- `enginemailer_send_transactional_email`: Send transactional email. WRITE, SENDS ONE EMAIL NOW and cannot be undone: submits a transactional email to one recipient (plus optional CC/BCC). Needs a sender address on a verified domain; give either subject + content\_html, or a template\_id from the Enginemailer portal (the template supplies subject and sender name). Total message incl. attachments max 5 MB. Confirm the recipient and text with the user first; set confirm to true only then.
- `enginemailer_start_transactional_report_export`: Start transactional report export. Start a CSV export of the transactional email delivery report for a period (start date at most 60 days back). Returns an export id; poll it with enginemailer\_check\_transactional\_report\_export. Creates a report file only; nothing is sent.

### Your UsefulAPI plan (4)

- `enginemailer_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `enginemailer_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Enginemailer tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `enginemailer_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Enginemailer (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `enginemailer_cancel_subscription`: Cancel the paid plan. Cancel every paid Enginemailer subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run enginemailer\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Enginemailer in Claude or ChatGPT?

Look up a subscriber by email. Check campaign results or list unsent campaigns. Add, update or unsubscribe a subscriber. Create a campaign, pick recipients and send it. Send a transactional email to one person. Export the transactional email report. See [what you can do](https://usefulapi.io/enginemailer/#uses) for the details.

### Is this an official Enginemailer product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Enginemailer. The server calls the Enginemailer API with your own Enginemailer access, so it sees only the data that your account can see.

### How do I connect Enginemailer to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Enginemailer by UsefulAPI** and the URL `https://enginemailer.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Enginemailer API key**. Then turn on **Enginemailer by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http enginemailer https://enginemailer.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/enginemailer/#connect).

### How do I connect Enginemailer to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Enginemailer by UsefulAPI** and the URL `https://enginemailer.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Enginemailer API key**. Then install **Enginemailer by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Enginemailer MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Enginemailer API key**. See [Before you connect](https://usefulapi.io/enginemailer/#setup) for where to find it.

### Do I put my Enginemailer key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Enginemailer API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Enginemailer credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Enginemailer API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Enginemailer.

### Can the AI change my Enginemailer data?

Yes, if you approve it. 9 of the 17 Enginemailer tools can create or change data. The other 8 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`enginemailer_usage_status` is free). They do not change the limits of the Enginemailer API, which still apply. Each subscription covers this Enginemailer server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `enginemailer_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `enginemailer_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `enginemailer_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Enginemailer tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `enginemailer_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Enginemailer MCP server page](https://usefulapi.io/enginemailer/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
