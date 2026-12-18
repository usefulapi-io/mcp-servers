# Kizeo Forms MCP server

> Read forms and submitted data; mark submissions as read in Kizeo Forms. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Kizeo Forms).

- Server URL: https://kizeo-forms.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/kizeo-forms/

## Connect Kizeo Forms to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Kizeo Forms by UsefulAPI, URL https://kizeo-forms.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Kizeo%20Forms%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fkizeo-forms.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http kizeo-forms https://kizeo-forms.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install kizeo-forms@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Kizeo Forms by UsefulAPI' https://kizeo-forms.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add kizeo-forms --url https://kizeo-forms.usefulapi.io/mcp`, then `codex mcp login kizeo-forms`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Kizeo Forms by UsefulAPI, URL https://kizeo-forms.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Kizeo Forms by UsefulAPI, URL https://kizeo-forms.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://kizeo-forms.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Kizeo Forms API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the token in your Kizeo Forms account (it needs an active licence). The vendor recommends a token for an administrator or group leader. Your token is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which forms do we have in Kizeo Forms, and what fields does the inspection form use?
- Show me the submissions from the last week of the site-visit form that mention a leak.
- Get the unread submissions for the CRM sync action and mark the ones I give you as read.
- What is in our external list of suppliers?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Kizeo Forms server only.

## Tools (14)

### Read only (9)

- `kizeo_list_forms`: List forms. List all forms in the Kizeo Forms account with their ids and names. Good first call to find a form\_id.
- `kizeo_get_form`: Get a form definition. Get one form's complete definition: its fields, their types and ids. Use it to read field names before filtering data.
- `kizeo_search_form_data`: Search form data. List the data records (submissions) of a form, with optional advanced filters and ordering. Pass form\_id `all` to search every form. Filter `operator` values are passed to Kizeo unchanged.
- `kizeo_get_form_data`: Get one data record. Get one data record (a submission) of a form, with all its field values and media names.
- `kizeo_get_unread_data`: Get unread data. Get the data records of a form that this action has not read yet, up to `limit`. Mark the ones you handled with kizeo\_mark\_data\_read.
- `kizeo_list_users`: List users. List the users of the Kizeo Forms account. The token's user may need administrator rights to see all users.
- `kizeo_list_groups`: List groups. List the groups of the Kizeo Forms account.
- `kizeo_list_external_lists`: List external lists. List the external lists (reference lists that the mobile forms use) with their ids and names.
- `kizeo_get_external_list`: Get an external list. Get one external list's definition, including its items.

### Changes data (1)

- `kizeo_mark_data_read`: Mark data as read. Mark data records as read for one action, so kizeo\_get\_unread\_data stops returning them for that action. Repeating the call has no further effect.

### Your UsefulAPI plan (4)

- `kizeo_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `kizeo_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Kizeo Forms tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `kizeo_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Kizeo Forms (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `kizeo_cancel_subscription`: Cancel the paid plan. Cancel every paid Kizeo Forms subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run kizeo\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Kizeo Forms in Claude or ChatGPT?

Find a form and its fields. Search submitted data. Work through unread submissions. Read users, groups and external lists. See [what you can do](https://usefulapi.io/kizeo-forms/#uses) for the details.

### Is this an official Kizeo Forms product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Kizeo Forms. The server calls the Kizeo Forms API with your own Kizeo Forms access, so it sees only the data that your account can see.

### How do I connect Kizeo Forms to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Kizeo Forms by UsefulAPI** and the URL `https://kizeo-forms.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Kizeo Forms API token**. Then turn on **Kizeo Forms by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http kizeo-forms https://kizeo-forms.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/kizeo-forms/#connect).

### How do I connect Kizeo Forms to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Kizeo Forms by UsefulAPI** and the URL `https://kizeo-forms.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Kizeo Forms API token**. Then install **Kizeo Forms by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Kizeo Forms MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Kizeo Forms API token**. See [Before you connect](https://usefulapi.io/kizeo-forms/#setup) for where to find it.

### Do I put my Kizeo Forms key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Kizeo Forms API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Kizeo Forms credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Kizeo Forms API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Kizeo Forms.

### Can the AI change my Kizeo Forms data?

Yes, if you approve it. 1 of the 10 Kizeo Forms tools can create or change data. The other 9 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`kizeo_usage_status` is free). They do not change the limits of the Kizeo Forms API, which still apply. Each subscription covers this Kizeo Forms server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `kizeo_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `kizeo_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `kizeo_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Kizeo Forms tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `kizeo_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Kizeo Forms MCP server page](https://usefulapi.io/kizeo-forms/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
