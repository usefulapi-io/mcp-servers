# Formcarry MCP server

> Read forms, submissions and webhook deliveries; mark submissions as spam in Formcarry. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Formcarry).

- Server URL: https://formcarry.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/formcarry/

## Connect Formcarry to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Formcarry by UsefulAPI, URL https://formcarry.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Formcarry%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fformcarry.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http formcarry https://formcarry.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install formcarry@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Formcarry by UsefulAPI' https://formcarry.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add formcarry --url https://formcarry.usefulapi.io/mcp`, then `codex mcp login formcarry`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Formcarry by UsefulAPI, URL https://formcarry.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Formcarry by UsefulAPI, URL https://formcarry.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://formcarry.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Formcarry team API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in Formcarry → **API** (dashboard). The key needs forms:read and submissions:read; submissions:write only for the spam tools. Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- How many submissions did my contact form get this week?
- Show me the unread submissions on the demo request form.
- Which webhook deliveries failed in the last day?
- Move this spam-looking submission to spam.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Formcarry server only.

## Tools (19)

### Read only (13)

- `formcarry_me`: Show the connected key. Show which Formcarry key or connection is in use: its scopes, the teams it covers and the forms it can access. Use it first to check what this connection is allowed to do.
- `formcarry_list_email_servers`: List email servers. List the email servers this team can send form notifications and auto replies through.
- `formcarry_list_forms`: List forms. List the forms this key can access, newest first, each with its full configuration (name, endpoint, notifications, redirects). Good first call to find a form id.
- `formcarry_get_form`: Get a form. Get one form by id with its full configuration: notification settings, after-submit behavior and spam protection.
- `formcarry_list_form_fields`: List form fields. List the field names a form collects, from its newest 2,000 submissions, most used first, with how many submissions carry each name and when it last arrived. Use the counts to spot renamed fields.
- `formcarry_list_submissions`: List submissions. List one form's submissions, newest first by default, with optional filters (status, read state, attachments, dates, country, text). Returns next\_cursor: pass it back as cursor for the next page; stop when it is null.
- `formcarry_get_submission`: Get a submission. Get one submission with all its fields, country, read state, spam flag and uploaded files.
- `formcarry_count_submissions`: Count submissions. Count one form's submissions that match the filters, without returning them. Add group\_by to count by day, week, month, country, spam, read, or field:\<name\>. Use it to size a question before listing.
- `formcarry_search_submissions`: Search submissions across forms. Search submissions across the 25 most recently active forms this key can read, or the forms you name in form\_ids. Returns matches grouped by form. The response says complete: false when the search did not reach every form or match; then narrow it with form\_ids, team\_id or dates.
- `formcarry_list_submission_deliveries`: Read submission deliveries. Show what happened to up to 20 submissions of one form: whether notification emails and webhooks were sent. Pass the submission ids as a comma-separated list.
- `formcarry_list_webhooks`: List webhooks. List the webhooks that send one form's submissions to an outside URL.
- `formcarry_get_webhook`: Get a webhook. Get one webhook of a form: its target URL, event settings and last delivery.
- `formcarry_list_webhook_deliveries`: List webhook deliveries. List the delivery attempts of one webhook, newest first, with status (succeeded, failed, retrying, pending, skipped). Filter by status, and page with before. Use it to debug a webhook that did not arrive.

### Changes data (2)

- `formcarry_mark_submission_spam`: Mark a submission as spam. Move one submission to spam. It leaves the inbox but is not deleted; formcarry\_restore\_submission undoes it. Needs the submissions:write scope.
- `formcarry_restore_submission`: Restore a submission from spam. Move one spam submission back to the inbox. Needs the submissions:write scope.

### Your UsefulAPI plan (4)

- `formcarry_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `formcarry_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Formcarry tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `formcarry_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Formcarry (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `formcarry_cancel_subscription`: Cancel the paid plan. Cancel every paid Formcarry subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run formcarry\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Formcarry in Claude or ChatGPT?

Count the submissions of a form. Read the unread submissions. Find why a notification or webhook did not arrive. Move a spam-looking submission out of the inbox. Search submissions across several forms. See [what you can do](https://usefulapi.io/formcarry/#uses) for the details.

### Is this an official Formcarry product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Formcarry. The server calls the Formcarry API with your own Formcarry access, so it sees only the data that your account can see.

### How do I connect Formcarry to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Formcarry by UsefulAPI** and the URL `https://formcarry.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Formcarry team API key**. Then turn on **Formcarry by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http formcarry https://formcarry.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/formcarry/#connect).

### How do I connect Formcarry to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Formcarry by UsefulAPI** and the URL `https://formcarry.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Formcarry team API key**. Then install **Formcarry by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Formcarry MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Formcarry team API key**. See [Before you connect](https://usefulapi.io/formcarry/#setup) for where to find it.

### Do I put my Formcarry key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Formcarry team API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Formcarry credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Formcarry API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Formcarry.

### Can the AI change my Formcarry data?

Yes, if you approve it. 2 of the 15 Formcarry tools can create or change data. The other 13 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`formcarry_usage_status` is free). They do not change the limits of the Formcarry API, which still apply. Each subscription covers this Formcarry server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `formcarry_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `formcarry_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `formcarry_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Formcarry tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `formcarry_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Formcarry MCP server page](https://usefulapi.io/formcarry/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
