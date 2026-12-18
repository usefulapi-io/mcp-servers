# OnePageCRM MCP server

> Read contacts, deals and tasks, and add contacts, notes or status changes in OnePageCRM. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by OnePageCRM).

- Server URL: https://onepagecrm.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/onepagecrm/

## Connect OnePageCRM to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name OnePageCRM by UsefulAPI, URL https://onepagecrm.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=OnePageCRM%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fonepagecrm.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http onepagecrm https://onepagecrm.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install onepagecrm@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'OnePageCRM by UsefulAPI' https://onepagecrm.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add onepagecrm --url https://onepagecrm.usefulapi.io/mcp`, then `codex mcp login onepagecrm`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name OnePageCRM by UsefulAPI, URL https://onepagecrm.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name OnePageCRM by UsefulAPI, URL https://onepagecrm.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://onepagecrm.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **OnePageCRM user ID** and **OnePageCRM API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find both in OnePageCRM → **Settings → API**, on the **Configuration** tab. The key grants full access to your account, so keep it private. It is used only to call the API on your behalf; it is never shown to anyone.

## Example requests

- Which deals are open in the sales pipeline, and what is each one worth?
- Show the contacts at Acme Ltd and their latest notes.
- Add a note to Jan Novak's contact that the proposal was sent today.
- Mark the follow-up call for Maria Lopez as done.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this OnePageCRM server only.

## Tools (20)

### Read only (12)

- `onepagecrm_get_account`: Get account settings. Return the account's lead sources, deal stages, tags and the logged-in user's settings (date format, time zone). The request-signing key is left out. Good first call.
- `onepagecrm_list_users`: List users. List every user on the account with name, email, role and rights.
- `onepagecrm_list_pipelines`: List deal pipelines. List the account's deal pipelines with their ordered stages. Use the ids with onepagecrm\_list\_deals.
- `onepagecrm_list_statuses`: List contact statuses. List the contact statuses in their configured order, with counts. A contact's status field holds the system id used by change\_contact\_status.
- `onepagecrm_list_contacts`: List contacts. List the contacts you can access, filtered by search text, owner, company, status, tag, e-mail, phone or star.
- `onepagecrm_get_contact`: Get contact. Return one contact with its phones, e-mails, addresses, tags, status and custom fields.
- `onepagecrm_list_notes`: List notes. List the notes logged against contacts, optionally for one contact or company.
- `onepagecrm_list_companies`: List companies. List companies, filtered by search text, owner, status or tag.
- `onepagecrm_get_company`: Get company. Return one company with its fields and linked contacts.
- `onepagecrm_list_deals`: List deals. List deals, filtered by search text, status, owner, contact, company or pipeline.
- `onepagecrm_get_deal`: Get deal. Return one deal with its value, stage, contact and custom fields.
- `onepagecrm_list_actions`: List actions. List next actions (tasks), filtered by status (asap, date, date\_time, waiting, queued, queued\_with\_date, done), contact, company or assignee.

### Changes data (4)

- `onepagecrm_create_contact`: Create contact. Create one contact. Give last\_name or company\_name (one is required). Nothing is e-mailed.
- `onepagecrm_create_contact_note`: Add note to contact. Log a note against one contact. Optionally link it to a deal.
- `onepagecrm_change_contact_status`: Change contact status. Move one contact to another status (for example from lead to customer).
- `onepagecrm_mark_action_done`: Mark action done. Mark one action (task) complete.

### Your UsefulAPI plan (4)

- `onepagecrm_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `onepagecrm_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the OnePageCRM tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `onepagecrm_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for OnePageCRM (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `onepagecrm_cancel_subscription`: Cancel the paid plan. Cancel every paid OnePageCRM subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run onepagecrm\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with OnePageCRM in Claude or ChatGPT?

Review open deals by pipeline. Look up a company and its notes. Find follow-up tasks. Log a call and move a lead forward. Add a contact and close a task. See [what you can do](https://usefulapi.io/onepagecrm/#uses) for the details.

### Is this an official OnePageCRM product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by OnePageCRM. The server calls the OnePageCRM API with your own OnePageCRM access, so it sees only the data that your account can see.

### How do I connect OnePageCRM to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **OnePageCRM by UsefulAPI** and the URL `https://onepagecrm.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **OnePageCRM user ID** and **OnePageCRM API key**. Then turn on **OnePageCRM by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http onepagecrm https://onepagecrm.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/onepagecrm/#connect).

### How do I connect OnePageCRM to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **OnePageCRM by UsefulAPI** and the URL `https://onepagecrm.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **OnePageCRM user ID** and **OnePageCRM API key**. Then install **OnePageCRM by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted OnePageCRM MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **OnePageCRM user ID** and **OnePageCRM API key**. See [Before you connect](https://usefulapi.io/onepagecrm/#setup) for where to find them.

### Do I put my OnePageCRM key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **OnePageCRM user ID** and **OnePageCRM API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my OnePageCRM credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the OnePageCRM API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in OnePageCRM.

### Can the AI change my OnePageCRM data?

Yes, if you approve it. 4 of the 16 OnePageCRM tools can create or change data. The other 12 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`onepagecrm_usage_status` is free). They do not change the limits of the OnePageCRM API, which still apply. Each subscription covers this OnePageCRM server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `onepagecrm_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `onepagecrm_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `onepagecrm_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a OnePageCRM tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `onepagecrm_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [OnePageCRM MCP server page](https://usefulapi.io/onepagecrm/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
