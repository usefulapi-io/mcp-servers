# Aventra MCP server

> Read companies, contacts, tasks and offers; create and update records in Aventra. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Aventra).

- Server URL: https://aventra.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/aventra/

## Connect Aventra to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Aventra by UsefulAPI, URL https://aventra.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Aventra%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Faventra.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http aventra https://aventra.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install aventra@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Aventra by UsefulAPI' https://aventra.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add aventra --url https://aventra.usefulapi.io/mcp`, then `codex mcp login aventra`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Aventra by UsefulAPI, URL https://aventra.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Aventra by UsefulAPI, URL https://aventra.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://aventra.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Aventra API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

A workspace administrator creates the key in Aventra → **Innstillinger → API-nøkler** and chooses its permissions per resource. The key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which companies in our CRM are still leads, and who owns them?
- Create a follow-up task for Anna on Friday to call Nordic Parts about the renewal.
- Mark the offer for the Nordic Parts renewal as accepted.
- Add a note to the company with orgnr 923456789 that they asked for a demo.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Aventra server only.

## Tools (24)

### Read only (9)

- `aventra_get_account`: Check connection. Check that the API key works. Returns the workspace (tenant\_id), the key's user\_id and the permissions bitmask.
- `aventra_list_users`: List workspace users. List the users of the workspace (id, email, name). Use the id as user\_id when you create a task or an offer.
- `aventra_list_companies`: List companies. List companies in the workspace, newest first, with status, contact details and assignee.
- `aventra_get_company`: Get company. Get one company by its organisation number (orgnr).
- `aventra_get_contact`: Get contact. Get one contact by id, including its notes.
- `aventra_list_contact_points`: List contact details. List the contact details of a contact (email, phone, mobile or other).
- `aventra_list_contact_companies`: List contact's companies. List the companies a contact is linked to, with the role of each link.
- `aventra_get_task`: Get task. Get one follow-up task by id.
- `aventra_get_offer`: Get offer. Get one offer (sales opportunity) by id.

### Changes data (11)

- `aventra_create_company`: Create company. Create a company from its organisation number, or find it if it exists (Aventra fills the name and registry data). Optional status, assignee and contact details.
- `aventra_update_company`: Update company. Change the status, assignee or contact details of a company. Only the fields you pass change.
- `aventra_add_company_note`: Add company note. Add a text note to a company.
- `aventra_create_contact`: Create contact. Create a person contact with an optional plain-text note. Link it to a company with aventra\_link\_contact\_company.
- `aventra_update_contact`: Update contact. Change the name or the plain-text note of a contact. Only the fields you pass change.
- `aventra_add_contact_detail`: Add contact detail. Add a contact detail (email, phone, mobile or other) to a contact.
- `aventra_link_contact_company`: Link contact to company. Link a contact to a company with an optional role, e.g. CEO.
- `aventra_create_task`: Create task. Create a follow-up task for a workspace user. due\_date is an ISO 8601 date-time.
- `aventra_update_task`: Update or complete task. Change a task, or mark it completed (completed: true). Only the fields you pass change.
- `aventra_create_offer`: Create offer. Create an offer (sales opportunity) for a company, owned by a workspace user. Revenue is in whole NOK excluding VAT.
- `aventra_update_offer`: Update offer. Change an offer, for example its status or revenue. Only the fields you pass change.

### Your UsefulAPI plan (4)

- `aventra_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `aventra_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Aventra tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `aventra_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Aventra (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `aventra_cancel_subscription`: Cancel the paid plan. Cancel every paid Aventra subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run aventra\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Aventra in Claude or ChatGPT?

Review companies and their status. Create a follow-up task for a colleague. Track an offer through the sales stages. Add a company from its organisation number. Keep contact details and links up to date. See [what you can do](https://usefulapi.io/aventra/#uses) for the details.

### Is this an official Aventra product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Aventra. The server calls the Aventra API with your own Aventra access, so it sees only the data that your account can see.

### How do I connect Aventra to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Aventra by UsefulAPI** and the URL `https://aventra.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Aventra API key**. Then turn on **Aventra by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http aventra https://aventra.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/aventra/#connect).

### How do I connect Aventra to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Aventra by UsefulAPI** and the URL `https://aventra.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Aventra API key**. Then install **Aventra by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Aventra MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Aventra API key**. See [Before you connect](https://usefulapi.io/aventra/#setup) for where to find it.

### Do I put my Aventra key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Aventra API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Aventra credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Aventra API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Aventra.

### Can the AI change my Aventra data?

Yes, if you approve it. 11 of the 20 Aventra tools can create or change data. The other 9 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`aventra_usage_status` is free). They do not change the limits of the Aventra API, which still apply. Each subscription covers this Aventra server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `aventra_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `aventra_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `aventra_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Aventra tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `aventra_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Aventra MCP server page](https://usefulapi.io/aventra/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
