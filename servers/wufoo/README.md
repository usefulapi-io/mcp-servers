# Wufoo MCP server

> Read forms, fields, entries, reports and comments by field title, and submit entries. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Wufoo).

- Server URL: https://wufoo.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/wufoo/

## Connect Wufoo to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Wufoo by UsefulAPI, URL https://wufoo.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Wufoo%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fwufoo.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http wufoo https://wufoo.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install wufoo@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Wufoo by UsefulAPI' https://wufoo.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add wufoo --url https://wufoo.usefulapi.io/mcp`, then `codex mcp login wufoo`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Wufoo by UsefulAPI, URL https://wufoo.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Wufoo by UsefulAPI, URL https://wufoo.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://wufoo.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Wufoo account subdomain** and **Wufoo API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

The subdomain is the first part of your Wufoo address (`fishbowl` in `fishbowl.wufoo.com`). Find the API key in Wufoo → **Form Manager → Account → API Information** (or a form's **More → API Information**). Your credentials are used only to call the API on your behalf and to derive a private account id; they are never shown to anyone.

## Example requests

- How many entries has my contact form received so far?
- Show the latest 10 entries on my event signup form with readable field names.
- How many signups came in on my newsletter form this month?
- What comments has my team left on entries of my order form?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Wufoo server only.

## Tools (22)

### Read only (15)

- `wufoo_list_forms`: List forms. List the forms the API key's user can access: name, description, hash (permanent identifier), URL title, public/private, start/end dates, entry limit, created/updated timestamps. Set includeTodayCount to add EntryCountToday.
- `wufoo_get_form`: Get one form. Fetch one form's settings by hash or URL title — name, description, confirmation message, notification emails, public flag, language, start/end dates, entry limit and links.
- `wufoo_get_form_fields`: Get form fields. The field structure of a form: each field's Title, Type, API ID (Field###, used for filters, sorting and submissions), required flag, default value and page. Checkbox, name, address and likert fields list SubFields with their own IDs; multiple-choice, dropdown and likert fields list Choices. Admin-only fields are not returned.
- `wufoo_list_form_entries`: List form entries. List a form's submitted entries (as in the Entry Manager), keyed by field API ID (Field105…) plus EntryId, DateCreated, CreatedBy, DateUpdated, UpdatedBy. Filter like the Entry Manager (Filter1=Field105 Contains foo, combined with match AND/OR), sort by any field ID, and page with pageStart/pageSize (max 100). For entries keyed by human field titles use wufoo\_get\_labeled\_entries.
- `wufoo_get_labeled_entries`: Get entries keyed by field title. Fetch a page of a form's entries with every Field### key replaced by the field's human title — e.g. "Email", or "Title — Label" for sub-fields of checkbox, name, address and likert fields ("Name — First", "Address — City"). EntryId, DateCreated and the other default/system keys stay as they are. Empty values are dropped unless includeEmpty is set. Also returns fieldIds (title → API ID) for building filters or submissions. Takes the same paging, sorting and filter arguments as wufoo\_list\_form\_entries.
- `wufoo_count_form_entries`: Count form entries. Count a form's entries — all of them, or only those matching filters (same filter format as wufoo\_list\_form\_entries). Useful to plan paging. Returns {EntryCount}.
- `wufoo_list_form_comments`: List entry comments. List the comments team members left on a form's entries in the Entry Manager: CommentId, EntryId, Text, CommentedBy, DateCreated. Optionally only for one entry. Page with pageStart/pageSize (max 100).
- `wufoo_count_form_comments`: Count entry comments. Count all comments on a form's entries. Returns {Count}.
- `wufoo_list_reports`: List reports. List the reports the API key's user can access: name, description, hash, URL title, public flag and created/updated timestamps.
- `wufoo_get_report`: Get one report. Fetch one report by hash or URL title.
- `wufoo_get_report_fields`: Get report fields. The field structure of the form a report is built on (same shape as wufoo\_get\_form\_fields).
- `wufoo_list_report_entries`: List report entries. The entries that make up a report — what its datagrid widget or an export would show, keyed by field API ID. Wufoo documents no paging or filter parameters for this endpoint.
- `wufoo_count_report_entries`: Count report entries. Count the entries in a report. Returns {EntryCount}.
- `wufoo_list_report_widgets`: List report widgets. The chart, graph (pie/bar/line) and big-number widgets on a report: Name, Type, TypeDesc, Size and Hash (the hash embeds the widget). Text and datagrid widgets are not returned.
- `wufoo_list_users`: List account users. List the account's users: name, email, timezone, company, owner/admin flags and create-forms/reports/themes permissions. Each user's API key is redacted from the result.

### Changes data (3)

- `wufoo_submit_entry`: Submit a form entry. WRITE: submits a new entry to a form, exactly as if someone filled it in — it is stored and triggers the form's notifications, webhooks and integrations. Keys are field API IDs from wufoo\_get\_form\_fields (Field1, Field105…); fields with sub-fields (name, address, checkbox) take one key per sub-field ID. Dates must be YYYYMMDD. Field validation and form limits still apply: a rejected submission returns each field error. Limited by Wufoo to 50 submissions per user per 5 minutes.
- `wufoo_add_webhook`: Add a webhook. WRITE: adds a webhook to a form, so Wufoo POSTs every new entry to the given URL. Idempotent per URL: calling again with the same URL updates its handshake key / metadata setting instead of adding a duplicate. Forms allow at most 10 integrations. Returns WebHookPutResult.Hash — keep it, it is needed to delete the webhook.
- `wufoo_delete_webhook`: Delete a webhook. WRITE: removes a webhook from a form; the receiving URL stops getting new entries immediately. Needs the webhook hash returned by wufoo\_add\_webhook (Wufoo has no endpoint to list webhooks).

### Your UsefulAPI plan (4)

- `wufoo_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `wufoo_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Wufoo tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `wufoo_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Wufoo (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `wufoo_cancel_subscription`: Cancel the paid plan. Cancel every paid Wufoo subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run wufoo\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Wufoo in Claude or ChatGPT?

Count a form's entries, all or filtered. Read the latest entries with readable field names. Read the comments the team left on entries. Review reports, their entries and widgets. Submit an entry to a form. Add or remove a webhook on a form. See [what you can do](https://usefulapi.io/wufoo/#uses) for the details.

### Is this an official Wufoo product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Wufoo. The server calls the Wufoo API with your own Wufoo access, so it sees only the data that your account can see.

### How do I connect Wufoo to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Wufoo by UsefulAPI** and the URL `https://wufoo.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Wufoo account subdomain** and **Wufoo API key**. Then turn on **Wufoo by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http wufoo https://wufoo.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/wufoo/#connect).

### How do I connect Wufoo to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Wufoo by UsefulAPI** and the URL `https://wufoo.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Wufoo account subdomain** and **Wufoo API key**. Then install **Wufoo by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Wufoo MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Wufoo account subdomain** and **Wufoo API key**. See [Before you connect](https://usefulapi.io/wufoo/#setup) for where to find them.

### Do I put my Wufoo key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Wufoo account subdomain** and **Wufoo API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Wufoo credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Wufoo API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Wufoo.

### Can the AI change my Wufoo data?

Yes, if you approve it. 3 of the 18 Wufoo tools can create or change data. The other 15 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`wufoo_usage_status` is free). They do not change the limits of the Wufoo API, which still apply. Each subscription covers this Wufoo server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `wufoo_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `wufoo_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `wufoo_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Wufoo tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `wufoo_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Wufoo MCP server page](https://usefulapi.io/wufoo/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
