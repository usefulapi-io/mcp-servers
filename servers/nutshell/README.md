# Nutshell MCP server

> Read leads, contacts and tasks; create leads, notes and tasks, and close leads in Nutshell. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Nutshell).

- Server URL: https://nutshell.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/nutshell/

## Connect Nutshell to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Nutshell by UsefulAPI, URL https://nutshell.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Nutshell%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fnutshell.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http nutshell https://nutshell.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install nutshell@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Nutshell by UsefulAPI' https://nutshell.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add nutshell --url https://nutshell.usefulapi.io/mcp`, then `codex mcp login nutshell`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Nutshell by UsefulAPI, URL https://nutshell.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Nutshell by UsefulAPI, URL https://nutshell.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://nutshell.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Nutshell user email** and **Nutshell API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the key in Nutshell → **Setup → API keys**. The key acts as that user and sees the same data. It is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which leads in my pipeline are worth more than 10,000 and still open?
- Show the contact details and recent notes for Jane Smith at Acme.
- Create a follow-up task for the owner of lead 1003 due next Monday.
- Close the Brightwell lead as won and add a note that the contract was signed.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Nutshell server only.

## Tools (25)

### Read only (16)

- `nutshell_list_accounts`: List accounts. List accounts (companies and organizations) with their owners, types and custom fields.
- `nutshell_get_account`: Get account. Get one account by its API ID, for example 3-accounts.
- `nutshell_list_contacts`: List contacts. List contacts (people) with their email, phone, company and custom fields.
- `nutshell_get_contact`: Get contact. Get one contact by its API ID, for example 3-contacts.
- `nutshell_list_leads`: List leads. List leads (deals) with their value, status, owner, pipeline stage and confidence. Use filter, for example status or owner.
- `nutshell_get_lead`: Get lead. Get one lead by its API ID, for example 1003-leads, with its links to products, contacts and tags.
- `nutshell_list_lead_outcomes`: List lead outcomes. List the outcomes a lead can close with, for example won or lost, with their IDs. Use an ID with nutshell\_set\_lead\_status.
- `nutshell_list_pipelines`: List pipelines. List pipelines (stagesets) in the instance, including archived ones.
- `nutshell_list_stages`: List stages. List the active stages of the active pipelines that the authenticated user can see.
- `nutshell_list_sources`: List lead sources. List the sources that leads can come from, for example a website form or a referral.
- `nutshell_list_tags`: List tags. List tags used to group leads, contacts and accounts.
- `nutshell_list_users`: List users. List the users of the Nutshell instance, for example to find a lead owner or task assignee.
- `nutshell_get_user`: Get user. Get one user by its API ID, for example 1-users.
- `nutshell_list_activities`: List activities. List activities (calls, meetings, emails) between users and contacts. Use filter, for example dateMin or dateMax as Unix timestamps.
- `nutshell_list_tasks`: List tasks. List tasks. Use filter, for example assignee, relatedEntity, dateMin or dateMax.
- `nutshell_list_notes`: List notes. List notes attached to leads, contacts and accounts.

### Changes data (5)

- `nutshell_create_lead`: Create lead. Create one lead. The description becomes the lead name.
- `nutshell_create_note`: Create note. Add a note to a lead, contact or account.
- `nutshell_create_task`: Create task. Create a task, optionally linked to an entity and assigned to a user.
- `nutshell_update_lead`: Update lead. Change one lead with a JSON Patch list. Each operation is {"op": "replace"|"add"|"remove", "path": "/leads/0/\<field\>", "value": ...}.
- `nutshell_set_lead_status`: Set lead status. Close a lead with an outcome, for example won or lost. Get the outcome IDs from nutshell\_list\_lead\_outcomes.

### Your UsefulAPI plan (4)

- `nutshell_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `nutshell_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Nutshell tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `nutshell_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Nutshell (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `nutshell_cancel_subscription`: Cancel the paid plan. Cancel every paid Nutshell subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run nutshell\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Nutshell in Claude or ChatGPT?

Review open leads and their value. Look up contacts and read the notes. Review tasks and recent activities. Create a follow-up task for a lead. Close a lead as won or lost. See [what you can do](https://usefulapi.io/nutshell/#uses) for the details.

### Is this an official Nutshell product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Nutshell. The server calls the Nutshell API with your own Nutshell access, so it sees only the data that your account can see.

### How do I connect Nutshell to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Nutshell by UsefulAPI** and the URL `https://nutshell.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Nutshell user email** and **Nutshell API key**. Then turn on **Nutshell by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http nutshell https://nutshell.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/nutshell/#connect).

### How do I connect Nutshell to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Nutshell by UsefulAPI** and the URL `https://nutshell.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Nutshell user email** and **Nutshell API key**. Then install **Nutshell by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Nutshell MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Nutshell user email** and **Nutshell API key**. See [Before you connect](https://usefulapi.io/nutshell/#setup) for where to find them.

### Do I put my Nutshell key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Nutshell user email** and **Nutshell API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Nutshell credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Nutshell API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Nutshell.

### Can the AI change my Nutshell data?

Yes, if you approve it. 5 of the 21 Nutshell tools can create or change data. The other 16 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`nutshell_usage_status` is free). They do not change the limits of the Nutshell API, which still apply. Each subscription covers this Nutshell server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `nutshell_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `nutshell_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `nutshell_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Nutshell tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `nutshell_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Nutshell MCP server page](https://usefulapi.io/nutshell/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
