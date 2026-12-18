# GoFormz MCP server

> Read GoFormz templates, forms, groups and data sources; create and update forms and rows. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by GoFormz).

- Server URL: https://goformz.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/goformz/

## Connect GoFormz to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name GoFormz by UsefulAPI, URL https://goformz.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=GoFormz%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fgoformz.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http goformz https://goformz.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install goformz@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'GoFormz by UsefulAPI' https://goformz.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add goformz --url https://goformz.usefulapi.io/mcp`, then `codex mcp login goformz`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name GoFormz by UsefulAPI, URL https://goformz.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name GoFormz by UsefulAPI, URL https://goformz.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://goformz.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **GoFormz Client ID** and **GoFormz Client Secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

In the GoFormz web app open **Settings**, then **API Access**. Copy the Client ID and the Client Secret (the secret is shown once; use Regenerate if you lost it). API access depends on your GoFormz plan and has a daily call quota; ask your GoFormz account manager if the API Access page is missing. They are used only to call the GoFormz API on your behalf; they are never shown to anyone.

## Example requests

- Which forms were completed this week for the Safety Inspection template?
- Show every field value on form 170f4764-293c-4e94-b0b1-6d72ea778825.
- Create a draft Work Order form for Acme and assign it to Maria.
- Export the completed Delivery Receipt form to PDF and give me the download link.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per account, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per account, 100,000 tool calls / month
- Max: $95/mo · $950/yr per account, 1,000,000 tool calls / month

Each paid plan covers this GoFormz server only.

## Tools (27)

### Read only (17)

- `goformz_list_templates`: List templates. List the form templates of the account (id, name). Use a template id to list its forms or to create a form.
- `goformz_get_template`: Get a template. Get one template by id.
- `goformz_list_forms`: List forms. List forms (filled-in instances of templates) with name, status (draft or complete), last update date and assignment. Field values are NOT included: call goformz\_get\_form for those. Filter by name prefix, status or last-updated date.
- `goformz_list_template_forms`: List forms of a template. List the forms created from one template (name, status, last update date). Field values are not included.
- `goformz_get_form`: Get a form. Get one form with all its field values (text, numbers, dates, checkboxes, table rows, signature/image references), status, assignment and template version.
- `goformz_list_groups`: List groups. List user groups (forms can be assigned to a group).
- `goformz_get_group`: Get a group. Get one group by id.
- `goformz_list_users`: List users. List the account's users (id, username, first and last name). A user id is needed to assign a new form.
- `goformz_get_user`: Get a user. Get one user by id.
- `goformz_list_datasources`: List data sources. List data sources (lookup tables that feed dropdown and database fields in templates).
- `goformz_get_datasource`: Get a data source. Get one data source: its name, columns and indexed columns.
- `goformz_list_datasource_rows`: List data source rows. List the rows of a data source. Each row has an id, a keyColumn (the lookup key) and a value (a JSON-encoded array of the column values).
- `goformz_get_datasource_row`: Get a data source row. Get one data source row by id.
- `goformz_list_webhooks`: List webhooks. List the webhooks that call a URL when a form of a template is completed (event form.complete). Read-only.
- `goformz_get_queue_item`: Get an async job status. Check a queued job, for example the PDF export started by goformz\_export\_form\_pdf. Returns status (and progressIndicator); when it is Completed, redirectUrl points at the result (a /v2/files/{id} URL: pass that id to goformz\_get\_file).
- `goformz_get_file`: Get a file. Get a file summary: type, created date and a temporary download `link` (it expires; see linkExpiration). Use it for an exported PDF or a form image/signature. The file itself is not downloaded here.
- `goformz_get_pdf_export`: Get a PDF export. Get the metadata of a PDF export of a form, including the temporary download `link` once the PDF is ready.

### Changes data (6)

- `goformz_export_form_pdf`: Export a form to PDF. WRITE: start a PDF export of a form (the form is not changed; GoFormz creates a PDF file). The reply gives the queue\_id of the job: poll goformz\_get\_queue\_item until Completed, then read the file with goformz\_get\_file using the id in redirectUrl.
- `goformz_create_form`: Create a form. WRITE: create a new draft form from a template, optionally pre-filled and assigned to a user or group (assignment is only possible at creation). Field keys are the template's field names (or ids) and the values are field objects such as {"text": "Acme"}; see goformz\_get\_form on an existing form of the template for each field's shape. Each call creates another form.
- `goformz_update_form`: Update a form. WRITE: change a form's name and/or field values (partial update: only the fields given change; a null value clears a field). Does NOT change the status and does not trigger workflows; to re-run completion workflows use goformz\_set\_form\_status draft, update, then complete.
- `goformz_set_form_status`: Complete or re-open a form. WRITE: mark a form complete (this can trigger the template's completion workflows and webhooks) or re-open it as a draft so it can be edited.
- `goformz_create_datasource_row`: Add a data source row. WRITE: add a row to a data source. key\_column is the lookup key; values are the column values in the data source's column order (see goformz\_get\_datasource). Each call adds another row.
- `goformz_update_datasource_row`: Update a data source row. WRITE: replace a data source row's key and values (the whole row is replaced; send every column).

### Your UsefulAPI plan (4)

- `goformz_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `goformz_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the GoFormz tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `goformz_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for GoFormz (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `goformz_cancel_subscription`: Cancel the paid plan. Cancel every paid GoFormz subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run goformz\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with GoFormz in Claude or ChatGPT?

Find completed forms for a template. Create and assign a draft form. Correct a form's field values. Export a finished form to PDF. Keep dropdown lookup tables up to date. Reopen or complete a form. See [what you can do](https://usefulapi.io/goformz/#uses) for the details.

### Is this an official GoFormz product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by GoFormz. The server calls the GoFormz API with your own GoFormz access, so it sees only the data that your account can see.

### Can I use this server with patient data (PHI)?

No. Do not use this server with protected health information (PHI). We do not sign HIPAA Business Associate Agreements (BAAs). See [Terms, Health data](https://usefulapi.io/terms/#5-acceptable-use).

### How do I connect GoFormz to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **GoFormz by UsefulAPI** and the URL `https://goformz.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **GoFormz Client ID** and **GoFormz Client Secret**. Then turn on **GoFormz by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http goformz https://goformz.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/goformz/#connect).

### How do I connect GoFormz to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **GoFormz by UsefulAPI** and the URL `https://goformz.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **GoFormz Client ID** and **GoFormz Client Secret**. Then install **GoFormz by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted GoFormz MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **GoFormz Client ID** and **GoFormz Client Secret**. See [Before you connect](https://usefulapi.io/goformz/#setup) for where to find them.

### Do I put my GoFormz key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **GoFormz Client ID** and **GoFormz Client Secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my GoFormz credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the GoFormz API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in GoFormz.

### Can the AI change my GoFormz data?

Yes, if you approve it. 6 of the 23 GoFormz tools can create or change data. The other 17 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`goformz_usage_status` is free). They do not change the limits of the GoFormz API, which still apply. Each subscription covers this GoFormz server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `goformz_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `goformz_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `goformz_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a GoFormz tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `goformz_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [GoFormz MCP server page](https://usefulapi.io/goformz/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
