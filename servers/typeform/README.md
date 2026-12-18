# Typeform MCP server

> Read forms, responses, themes and webhooks; create forms and set webhooks in Typeform. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Typeform).

- Server URL: https://typeform.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/typeform/

## Connect Typeform to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Typeform by UsefulAPI, URL https://typeform.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Typeform%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Ftypeform.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http typeform https://typeform.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install typeform@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Typeform by UsefulAPI' https://typeform.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add typeform --url https://typeform.usefulapi.io/mcp`, then `codex mcp login typeform`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Typeform by UsefulAPI, URL https://typeform.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Typeform by UsefulAPI, URL https://typeform.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://typeform.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Typeform account region** and **Typeform personal access token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in Typeform → **Account → Personal tokens**. Pick the scopes you need (forms, responses, webhooks, workspaces, themes, images). Your token is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which of my forms got the most responses last month?
- Show me the answers from the last 20 submissions to our onboarding form.
- Create a short feedback form with a rating question and an email field.
- Which webhooks are set up on our lead capture form?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Typeform server only.

## Tools (18)

### Read only (12)

- `typeform_list_workspaces`: List workspaces. List the workspaces you can access, with their form counts. Use this to find a workspace\_id for typeform\_list\_forms.
- `typeform_get_workspace`: Get workspace. Get one workspace with its name, owning account and form count.
- `typeform_list_forms`: List forms. List forms in the account (public and private), with id, title, links and last update time. Good first call to find a form\_id.
- `typeform_get_form`: Get form. Get the full definition of one form: its fields, choices, logic, settings and theme.
- `typeform_list_responses`: List responses. List responses to one form, with answers, hidden fields, metadata and submission time. Use since/until for a date range, or after/before cursors for paging past 1,000 responses.
- `typeform_search_responses`: Search responses. Search responses to one form with filters: response ids, submission time intervals, tags, answers, metadata and hidden fields, combined with AND. Typeform API: POST /forms/{form\_id}/responses/search (read only; no data changes).
- `typeform_list_themes`: List themes. List the themes in the account (colors, fonts, background).
- `typeform_get_theme`: Get theme. Get one theme with its colors, fonts and background settings.
- `typeform_list_images`: List images. List the images uploaded to the account (id, file name, size and links).
- `typeform_get_image`: Get image. Get one uploaded image's metadata and links.
- `typeform_list_webhooks`: List webhooks. List the webhooks set up for one form (tag, URL, enabled state, event types).
- `typeform_get_webhook`: Get webhook. Get one webhook of a form by its tag.

### Changes data (2)

- `typeform_create_form`: Create form. Create a new form with a title and a list of fields (each with title and type, e.g. short\_text, email, multiple\_choice). Creates a new form in the account; it does not change existing forms.
- `typeform_set_webhook`: Create or update webhook. Create or replace the webhook with this tag on one form. Typeform then sends form response events to the URL. Calling it again with the same tag replaces the webhook.

### Your UsefulAPI plan (4)

- `typeform_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `typeform_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Typeform tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `typeform_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Typeform (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `typeform_cancel_subscription`: Cancel the paid plan. Cancel every paid Typeform subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run typeform\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Typeform in Claude or ChatGPT?

Find forms and read their responses. Search responses by answer or time. Read the fields and logic of a form. Create a new form. Send responses to a URL with a webhook. Review uploaded images. See [what you can do](https://usefulapi.io/typeform/#uses) for the details.

### Is this an official Typeform product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Typeform. The server calls the Typeform API with your own Typeform access, so it sees only the data that your account can see.

### How do I connect Typeform to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Typeform by UsefulAPI** and the URL `https://typeform.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Typeform account region** and **Typeform personal access token**. Then turn on **Typeform by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http typeform https://typeform.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/typeform/#connect).

### How do I connect Typeform to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Typeform by UsefulAPI** and the URL `https://typeform.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Typeform account region** and **Typeform personal access token**. Then install **Typeform by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Typeform MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Typeform account region** and **Typeform personal access token**. See [Before you connect](https://usefulapi.io/typeform/#setup) for where to find them.

### Do I put my Typeform key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Typeform account region** and **Typeform personal access token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Typeform credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Typeform API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Typeform.

### Can the AI change my Typeform data?

Yes, if you approve it. 2 of the 14 Typeform tools can create or change data. The other 12 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`typeform_usage_status` is free). They do not change the limits of the Typeform API, which still apply. Each subscription covers this Typeform server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `typeform_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `typeform_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `typeform_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Typeform tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `typeform_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Typeform MCP server page](https://usefulapi.io/typeform/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
