# Clientify MCP server

> Read contacts, companies, deals and tasks; create contacts, notes, deals and tasks in Clientify. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Clientify).

- Server URL: https://clientify.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/clientify/

## Connect Clientify to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Clientify by UsefulAPI, URL https://clientify.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Clientify%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fclientify.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http clientify https://clientify.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install clientify@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Clientify by UsefulAPI' https://clientify.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add clientify --url https://clientify.usefulapi.io/mcp`, then `codex mcp login clientify`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Clientify by UsefulAPI, URL https://clientify.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Clientify by UsefulAPI, URL https://clientify.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://clientify.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Clientify API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in Clientify → **Settings → API**. You need an admin account with the API add-on. Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which deals are in the negotiation stage, and what is their total value?
- Find the contact Maria Lopez and add a note that she asked for a demo next week.
- Create a follow-up task for tomorrow for each deal closing this month.
- Which of my open tasks are overdue?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Clientify server only.

## Tools (23)

### Read only (14)

- `clientify_list_contacts`: List contacts. List CRM contacts with search and paging.
- `clientify_get_contact`: Get a contact. Get one contact with its fields.
- `clientify_list_contact_tags`: List contact tags. List the tags used on contacts.
- `clientify_list_companies`: List companies. List CRM companies with search and paging.
- `clientify_get_company`: Get a company. Get one company with its fields.
- `clientify_list_deals`: List deals. List sales deals (opportunities), optionally in one pipeline stage.
- `clientify_get_deal`: Get a deal. Get one deal with its amount, stage and linked contacts.
- `clientify_list_pipelines`: List deal pipelines. List the deal pipelines and their stages. Use the ids with clientify\_create\_deal.
- `clientify_list_tasks`: List tasks. List CRM tasks (to-dos, calls, meetings).
- `clientify_get_task`: Get a task. Get one task with its due date, owner and status.
- `clientify_list_task_types`: List task types. List the task types. Use the id as 'type' with clientify\_create\_task.
- `clientify_list_users`: List users. List the users of the account (owners and assignees).
- `clientify_get_current_user`: Get the current user. Get the user that owns the API key (id and email).
- `clientify_list_custom_fields`: List custom fields. List the custom field definitions, optionally for one object type.

### Changes data (5)

- `clientify_create_contact`: Create a contact. Create a CRM contact. Check clientify\_list\_contacts first to avoid duplicates.
- `clientify_add_contact_note`: Add a note to a contact. Add a note to a contact's timeline.
- `clientify_create_deal`: Create a deal. Create a sales deal in a pipeline stage. Get pipeline and stage ids from clientify\_list\_pipelines.
- `clientify_create_task`: Create a task. Create a task (to-do, call or meeting). Give type (id from clientify\_list\_task\_types) or task\_type (text). Get user ids from clientify\_list\_users.
- `clientify_complete_task`: Complete a task. Mark a task as complete. Changes the task status.

### Your UsefulAPI plan (4)

- `clientify_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `clientify_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Clientify tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `clientify_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Clientify (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `clientify_cancel_subscription`: Cancel the paid plan. Cancel every paid Clientify subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run clientify\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Clientify in Claude or ChatGPT?

Review deals in each pipeline stage. Review tasks and their owners. Read a company and search the contact list. Add a new contact without duplicates. Create a follow-up task for a team member. Add a deal to a pipeline stage. See [what you can do](https://usefulapi.io/clientify/#uses) for the details.

### Is this an official Clientify product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Clientify. The server calls the Clientify API with your own Clientify access, so it sees only the data that your account can see.

### How do I connect Clientify to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Clientify by UsefulAPI** and the URL `https://clientify.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Clientify API key**. Then turn on **Clientify by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http clientify https://clientify.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/clientify/#connect).

### How do I connect Clientify to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Clientify by UsefulAPI** and the URL `https://clientify.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Clientify API key**. Then install **Clientify by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Clientify MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Clientify API key**. See [Before you connect](https://usefulapi.io/clientify/#setup) for where to find it.

### Do I put my Clientify key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Clientify API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Clientify credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Clientify API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Clientify.

### Can the AI change my Clientify data?

Yes, if you approve it. 5 of the 19 Clientify tools can create or change data. The other 14 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`clientify_usage_status` is free). They do not change the limits of the Clientify API, which still apply. Each subscription covers this Clientify server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `clientify_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `clientify_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `clientify_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Clientify tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `clientify_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Clientify MCP server page](https://usefulapi.io/clientify/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
