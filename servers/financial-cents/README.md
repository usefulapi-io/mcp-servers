# Financial Cents MCP server

> Read clients, contacts and projects; add clients, contacts and template projects in Financial Cents. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Financial Cents).

- Server URL: https://financial-cents.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/financial-cents/

## Connect Financial Cents to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Financial Cents by UsefulAPI, URL https://financial-cents.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Financial%20Cents%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Ffinancial-cents.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http financial-cents https://financial-cents.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install financial-cents@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Financial Cents by UsefulAPI' https://financial-cents.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add financial-cents --url https://financial-cents.usefulapi.io/mcp`, then `codex mcp login financial-cents`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Financial Cents by UsefulAPI, URL https://financial-cents.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Financial Cents by UsefulAPI, URL https://financial-cents.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://financial-cents.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Financial Cents personal access token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in Financial Cents → **Settings → API Settings** → New Token (the Scale plan and company-owner permission are required). Tokens last 6 months. Your token is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which clients have a project that is still open and due this week?
- Find the contact details for the client named Harbor Dental.
- Add a new contact to the client Riverside Plumbing.
- Create a month-end close project from our bookkeeping template for Acme Ltd.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Financial Cents server only.

## Tools (19)

### Read only (10)

- `financialcents_list_clients`: List clients. List the firm's clients with name, company and archive status. Use search\_field, search\_operation and search\_value to find one client, and page to read more.
- `financialcents_get_client`: Get a client. Get one client by id, with its contacts and archive status.
- `financialcents_list_client_contacts`: List a client's contacts. List the contacts (name, email, phone, mobile, address) that belong to one client.
- `financialcents_list_client_resources`: List a client's links and files. List the resources (labelled links) attached to one client.
- `financialcents_list_contacts`: List contacts. List contacts across all clients, with the client each one belongs to. Use the search options to find a person by name or email.
- `financialcents_get_contact`: Get a contact. Get one contact by id.
- `financialcents_list_projects`: List projects. List client projects with title, client, due date, billing rate and closed status. Use the search options to find one project.
- `financialcents_list_project_resources`: List a project's links and files. List the resources (labelled links) attached to one project.
- `financialcents_list_templates`: List project templates. List the project templates the firm can create projects from. Use one template id with financialcents\_create\_project\_from\_template.
- `financialcents_list_users`: List team members. List the team members of the firm, with their ids for use as reviewer or agent ids.

### Changes data (5)

- `financialcents_create_client`: Create a client. Create a new client. Optionally add a first contact with contact\_name, contact\_email, contact\_address and contact\_notes.
- `financialcents_update_client`: Rename a client. Change the display name of one client.
- `financialcents_create_client_contact`: Add a contact to a client. Add a contact to one client.
- `financialcents_update_contact`: Update a contact. Change the details of one contact. Only the fields you pass are sent.
- `financialcents_create_project_from_template`: Create a project from a template. Create a project from one template. Optionally set the title, the client\_id and the reviewer\_id. Use financialcents\_list\_templates for template ids.

### Your UsefulAPI plan (4)

- `financialcents_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `financialcents_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Financial Cents tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `financialcents_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Financial Cents (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `financialcents_cancel_subscription`: Cancel the paid plan. Cancel every paid Financial Cents subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run financialcents\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Financial Cents in Claude or ChatGPT?

Find projects that are open and due this week. Find a client and its contact details. Find a person across all clients. Open the links and files of a client or project. Add a new client with a first contact. Start a project from a template. See [what you can do](https://usefulapi.io/financial-cents/#uses) for the details.

### Is this an official Financial Cents product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Financial Cents. The server calls the Financial Cents API with your own Financial Cents access, so it sees only the data that your account can see.

### How do I connect Financial Cents to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Financial Cents by UsefulAPI** and the URL `https://financial-cents.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Financial Cents personal access token**. Then turn on **Financial Cents by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http financial-cents https://financial-cents.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/financial-cents/#connect).

### How do I connect Financial Cents to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Financial Cents by UsefulAPI** and the URL `https://financial-cents.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Financial Cents personal access token**. Then install **Financial Cents by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Financial Cents MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Financial Cents personal access token**. See [Before you connect](https://usefulapi.io/financial-cents/#setup) for where to find it.

### Do I put my Financial Cents key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Financial Cents personal access token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Financial Cents credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Financial Cents API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Financial Cents.

### Can the AI change my Financial Cents data?

Yes, if you approve it. 5 of the 15 Financial Cents tools can create or change data. The other 10 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`financialcents_usage_status` is free). They do not change the limits of the Financial Cents API, which still apply. Each subscription covers this Financial Cents server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `financialcents_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `financialcents_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `financialcents_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Financial Cents tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `financialcents_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Financial Cents MCP server page](https://usefulapi.io/financial-cents/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
