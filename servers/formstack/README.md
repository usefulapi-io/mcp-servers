# Formstack MCP server

> Browse Formstack forms, submissions and webhooks, search responses, and create submissions. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Formstack).

- Server URL: https://formstack.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/formstack/

## Connect Formstack to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Formstack by UsefulAPI, URL https://formstack.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Formstack%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fformstack.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http formstack https://formstack.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install formstack@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Formstack by UsefulAPI' https://formstack.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add formstack --url https://formstack.usefulapi.io/mcp`, then `codex mcp login formstack`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Formstack by UsefulAPI, URL https://formstack.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Formstack by UsefulAPI, URL https://formstack.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://formstack.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Formstack Personal Access Token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create one in Formstack → your account menu → **API → Personal Access Tokens** (it starts with `fs_pat_`). It acts as your Formstack user and follows that user's permissions; API access requires a paid Formstack plan. Your token is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- How many responses did my contact form get in the last 7 days?
- Show me the latest submissions on my customer survey form.
- Which people started my application form but never finished it?
- Find every submission that mentions Jane Smith across all my forms.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Formstack server only.

## Tools (26)

### Read only (14)

- `formstack_list_forms`: List forms. List the forms in the account, with submission counts, live URL and folder. Filter by name or folder and sort.
- `formstack_get_form`: Get one form. Fetch a form's details — name, URL, submission counts, settings — optionally with its full field list.
- `formstack_list_form_fields`: List a form's fields. List the fields on a form — id, label, type, required flag, options and logic — 25 per call by default (limit 1-100, offset to continue). Follow next\_offset until it is null. Use this to learn field IDs before searching or creating submissions.
- `formstack_list_form_submissions`: List a form's submissions. List a form's submissions, newest or oldest first, filtered by keyword, date range or specific field values. Set include\_data to get the answers.
- `formstack_count_form_submissions`: Count a form's submissions. Count a form's submissions, with a per-day breakdown over a lookback window of up to 7 days.
- `formstack_search_submissions`: Search submissions across all forms. Full-text search for submissions across every form in the account, e.g. by a person's email or name.
- `formstack_get_submission`: Get one submission. Fetch a single submission with every field's label, type, display value and parsed value, plus payment, approval and workflow status.
- `formstack_list_partial_submissions`: List a form's partial submissions. List entries respondents started but did not finish (Save & Resume / abandoned), with the same filters as submissions.
- `formstack_list_folders`: List folders. List the account's form folders and their subfolders.
- `formstack_get_folder`: Get one folder. Fetch a folder with its parent, permissions and direct subfolders.
- `formstack_list_webhooks`: List a form's webhooks. List the webhooks that push a form's submissions to external URLs, with their payload settings.
- `formstack_list_notification_emails`: List a form's notification emails. List the notification emails that alert your team when a form is submitted — recipients, subject, sender and logic.
- `formstack_list_confirmation_emails`: List a form's confirmation emails. List the confirmation emails sent to the person who submits a form — sender, subject, message and delay.
- `formstack_list_submit_actions`: List a form's submit actions. List what happens after a form is submitted — default processing, a custom message, or a redirect URL — with conditional logic.

### Changes data (8)

- `formstack_delete_submission`: Preview or delete one submission. Permanently delete ONE submission and all associated data. First call with submission\_id and its expected form\_id to preview. Show the preview to the user and obtain their explicit confirmation, then call the SAME ids with confirm:true and the returned preview\_token within 15 minutes. Changed records require a new preview. No bulk deletion, automatic replay or undo. A final read verifies absence; if unverified, inspect the submission before retrying. Formstack: GET, DELETE /submissions/{submissionId}.
- `formstack_create_submission`: Create a submission. Submit an entry to a form on someone's behalf. This is a real submission: it counts toward the form and can fire its notification emails, webhooks and integrations.
- `formstack_update_submission`: Update a submission. Change field values on an existing submission, or mark it read/unread. Only the fields you pass are changed.
- `formstack_create_prefill_url`: Create a prefilled form link. Generate a link to a live form with some fields already filled in — e.g. to send a customer a form with their name and account number pre-entered. Formstack stores the prefill and returns prefilledUrl.
- `formstack_update_form`: Update a form's settings. Rename a form, move it to a folder, change its submit-button text, timezone or language, or activate/deactivate it (with a message shown while inactive). Reversible.
- `formstack_create_form`: Create a form. WRITE: Create a new blank form, optionally in a folder. Fields are not added here; add them in the Formstack editor. Ask the user before creating a form.
- `formstack_create_folder`: Create a folder. Create a folder for organising forms, at the root or inside a parent folder.
- `formstack_create_webhook`: Create a webhook. Add a webhook that POSTs each new submission of a form to your URL.

### Your UsefulAPI plan (4)

- `formstack_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `formstack_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Formstack tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `formstack_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Formstack (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `formstack_cancel_subscription`: Cancel the paid plan. Cancel every paid Formstack subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run formstack\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Formstack in Claude or ChatGPT?

Count responses to a form by day. Read the latest submissions of a form. Find everything a person submitted. Find people who did not finish a form. Correct a submission or create a prefilled link. See [what you can do](https://usefulapi.io/formstack/#uses) for the details.

### Is this an official Formstack product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Formstack. The server calls the Formstack API with your own Formstack access, so it sees only the data that your account can see.

### How do I connect Formstack to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Formstack by UsefulAPI** and the URL `https://formstack.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Formstack Personal Access Token**. Then turn on **Formstack by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http formstack https://formstack.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/formstack/#connect).

### How do I connect Formstack to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Formstack by UsefulAPI** and the URL `https://formstack.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Formstack Personal Access Token**. Then install **Formstack by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Formstack MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Formstack Personal Access Token**. See [Before you connect](https://usefulapi.io/formstack/#setup) for where to find it.

### Do I put my Formstack key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Formstack Personal Access Token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Formstack credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Formstack API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Formstack.

### Can the AI change my Formstack data?

Yes, if you approve it. 8 of the 22 Formstack tools can create or change data. The other 14 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`formstack_usage_status` is free). They do not change the limits of the Formstack API, which still apply. Each subscription covers this Formstack server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `formstack_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `formstack_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `formstack_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Formstack tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `formstack_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Formstack MCP server page](https://usefulapi.io/formstack/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
