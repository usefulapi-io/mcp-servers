# Cognito Forms MCP server

> List forms and entries, read files, and create, update or delete entries in Cognito Forms. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Cognito Forms).

- Server URL: https://cognito-forms.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/cognito-forms/

## Connect Cognito Forms to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Cognito Forms by UsefulAPI, URL https://cognito-forms.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Cognito%20Forms%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fcognito-forms.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http cognito-forms https://cognito-forms.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install cognito-forms@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Cognito Forms by UsefulAPI' https://cognito-forms.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add cognito-forms --url https://cognito-forms.usefulapi.io/mcp`, then `codex mcp login cognito-forms`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Cognito Forms by UsefulAPI, URL https://cognito-forms.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Cognito Forms by UsefulAPI, URL https://cognito-forms.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://cognito-forms.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Cognito Forms API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in Cognito Forms → your organization → **Integrations → + New API Key**. Give it Form scope (to list forms) and Entry scope (to read and change entries). Copy the key at once: Cognito Forms cannot show it again.

## Example requests

- Which forms do we have, and how many entries did each receive this week?
- Show me the latest entry on our job application form.
- Update the status field on entry 42 of the support form to Resolved.
- Download the file attached to entry 11 on the proof of insurance form.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Cognito Forms server only.

## Tools (14)

### Read only (6)

- `cognitoforms_list_forms`: List forms. List the forms the API key can access, with each form's id and name. Good first call to find a form id.
- `cognitoforms_get_form_schema`: Get a form schema. Get a form's schema: field names, types and choices. Use the field names when you create or update entries.
- `cognitoforms_list_entries`: List entries in a view. List the entries of one form view through the OData service. Set count to get the total, or ids\_only to get entry ids only. The vendor OData reference does not list view ids, so pass the id of the view you want. OData: GET /api/odata/Forms({formId})/Views({viewId})/Entries.
- `cognitoforms_get_entry`: Get an entry. Get one entry with its field values and metadata (links to documents and the admin view).
- `cognitoforms_get_entry_file`: Get an entry file. Get an uploaded file from an entry: name, type, size and file link. The base64 body comes only when include\_content is true.
- `cognitoforms_get_entry_document`: Get a generated document. Get a document generated from an entry by a document template: name, type, size and file link. The base64 body comes only when include\_content is true.

### Changes data (4)

- `cognitoforms_create_entry`: Create an entry. Submit a new entry to a form with the given field values. The form's notifications, workflows and payments run as they do for a submission.
- `cognitoforms_update_entry`: Update an entry. Update the given field values of an existing entry. Fields you leave out keep their values.
- `cognitoforms_delete_entry`: Delete an entry. Permanently delete one entry, with its files and documents. Confirm the entry id first.
- `cognitoforms_set_public_link_availability`: Set public link availability. Set when the form's public link accepts submissions, with an optional message shown while it is closed. Dates use ISO 8601 date-times.

### Your UsefulAPI plan (4)

- `cognitoforms_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `cognitoforms_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Cognito Forms tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `cognitoforms_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Cognito Forms (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `cognitoforms_cancel_subscription`: Cancel the paid plan. Cancel every paid Cognito Forms subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run cognitoforms\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Cognito Forms in Claude or ChatGPT?

Review the latest entries on a form. Download a file uploaded to an entry. Update an entry with the right field names. Submit a new entry to a form. Close a form to new submissions. See [what you can do](https://usefulapi.io/cognito-forms/#uses) for the details.

### Is this an official Cognito Forms product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Cognito Forms. The server calls the Cognito Forms API with your own Cognito Forms access, so it sees only the data that your account can see.

### How do I connect Cognito Forms to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Cognito Forms by UsefulAPI** and the URL `https://cognito-forms.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Cognito Forms API key**. Then turn on **Cognito Forms by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http cognito-forms https://cognito-forms.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/cognito-forms/#connect).

### How do I connect Cognito Forms to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Cognito Forms by UsefulAPI** and the URL `https://cognito-forms.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Cognito Forms API key**. Then install **Cognito Forms by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Cognito Forms MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Cognito Forms API key**. See [Before you connect](https://usefulapi.io/cognito-forms/#setup) for where to find it.

### Do I put my Cognito Forms key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Cognito Forms API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Cognito Forms credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Cognito Forms API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Cognito Forms.

### Can the AI change my Cognito Forms data?

Yes, if you approve it. 4 of the 10 Cognito Forms tools can create or change data. The other 6 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`cognitoforms_usage_status` is free). They do not change the limits of the Cognito Forms API, which still apply. Each subscription covers this Cognito Forms server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `cognitoforms_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `cognitoforms_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `cognitoforms_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Cognito Forms tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `cognitoforms_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Cognito Forms MCP server page](https://usefulapi.io/cognito-forms/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
