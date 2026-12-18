# Glue Up MCP server

> Read Glue Up events, memberships, contacts, organizations and finance records. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Glue Up).

- Server URL: https://glue-up.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/glue-up/

## Connect Glue Up to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Glue Up by UsefulAPI, URL https://glue-up.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Glue%20Up%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fglue-up.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http glue-up https://glue-up.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install glue-up@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Glue Up by UsefulAPI' https://glue-up.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add glue-up --url https://glue-up.usefulapi.io/mcp`, then `codex mcp login glue-up`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Glue Up by UsefulAPI, URL https://glue-up.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Glue Up by UsefulAPI, URL https://glue-up.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://glue-up.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Glue Up API public key**, **Glue Up API private key** and **Region**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Glue Up gives API-enabled organizations a public/private key pair (see the [Glue Up open API v2 guide](https://support.glueup.com/hc/en-us/articles/46960548123673-Glue-Up-open-API-v2); API access is an add-on you request from Glue Up). Choose the region your organization is hosted in. The keys act for the whole organization. Event, membership and invoice records you request pass to your chosen AI client and its LLM provider. Revoke or replace the key pair with Glue Up to stop vendor access. Billing is per public key and region; replacing the public key changes the usage and billing identity. The optional organization id is only needed if Glue Up told you to send it with directory requests.

## Example requests

- Which of our events start in the next 30 days, and are they published?
- List the members of our directory whose company name starts with A.
- Which company memberships are in the software industry?
- Show the overdue invoices, newest first.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per API public key and region, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per API public key and region, 100,000 tool calls / month
- Max: $95/mo · $950/yr per API public key and region, 1,000,000 tool calls / month

Each paid plan covers this Glue Up server only.

## Tools (17)

### Read only (13)

- `glueup_list_events`: List events. List the organization's events with dates, venue and publication flags. Timestamps are epoch milliseconds. Filter by status (upcoming, ongoing, past), published / open-to-public flags, a start-date window or a title word.
- `glueup_list_membership_types`: List membership types. List the published membership types (tiers) with price versions, durations, member limits and whether approval is required.
- `glueup_list_members`: List directory members. List the active people in the membership directory: name, company, position, membership type, start date, contact data and custom properties. Returns personal data. basic=true returns only the basic public fields. Search a name, email or company; filter by any property (featured, familyName, properties.\<custom-field\>...).
- `glueup_get_member`: Get a directory member. Get one person from the membership directory by member id, with membership, contact data and custom properties. Returns personal data.
- `glueup_list_company_memberships`: List company memberships. List the active company memberships in the directory: company name, industry, membership type, start date, address and custom properties. basic=true returns only the basic fields. Filter by featured, industryCode, name prefix and more.
- `glueup_get_company_membership`: Get a company membership. Get one company membership by membership id, with its members, type, address and custom properties. Returns personal data.
- `glueup_list_individual_memberships`: List individual memberships. List the active individual (people) memberships in the directory, each with its person, membership type, start date and contact data. Returns personal data.
- `glueup_get_individual_membership`: Get an individual membership. Get one individual membership by membership id. Returns personal data.
- `glueup_list_industry_codes`: List industry codes. List the industry codes in use for People or Company memberships (the values for an industryCode filter).
- `glueup_get_directory_settings`: Get membership directory settings. Get the membership directory settings: who can see the directory, and the visibility of each form field and the enabled search fields.
- `glueup_get_application_forms`: Get membership application forms. Get the membership application forms: kind company or individual. all=false (default) returns the default form's items in listing order; all=true returns every form including custom ones, each with its items.
- `glueup_list_application_form_fields`: List application form fields. List every field of the company or individual membership application forms, including those of custom forms (keys, types, mandatory flags).
- `glueup_list_invoices`: List invoices. List the organization's finance invoices: number, currency, face total, balance due, purchaser, origin (e.g. EventTicket), voided flag and dates (epoch milliseconds). Filter by status (e.g. Overdue) or any property. Returns purchaser names and emails.

### Your UsefulAPI plan (4)

- `glueup_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `glueup_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Glue Up tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `glueup_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Glue Up (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `glueup_cancel_subscription`: Cancel the paid plan. Cancel every paid Glue Up subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run glueup\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Glue Up in Claude or ChatGPT?

Review upcoming events. Find a member’s contact details. Inspect company memberships. Review overdue invoices. See [what you can do](https://usefulapi.io/glue-up/#uses) for the details.

### Is this an official Glue Up product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Glue Up. The server calls the Glue Up API with your own Glue Up access, so it sees only the data that your account can see.

### How do I connect Glue Up to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Glue Up by UsefulAPI** and the URL `https://glue-up.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Glue Up API public key**, **Glue Up API private key** and **Region**. Then turn on **Glue Up by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http glue-up https://glue-up.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/glue-up/#connect).

### How do I connect Glue Up to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Glue Up by UsefulAPI** and the URL `https://glue-up.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Glue Up API public key**, **Glue Up API private key** and **Region**. Then install **Glue Up by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Glue Up MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Glue Up API public key**, **Glue Up API private key** and **Region**. See [Before you connect](https://usefulapi.io/glue-up/#setup) for where to find them.

### Do I put my Glue Up key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Glue Up API public key**, **Glue Up API private key** and **Region**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Glue Up credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Glue Up API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Glue Up.

### Can the AI change my Glue Up data?

All 13 Glue Up tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`glueup_usage_status` is free). They do not change the limits of the Glue Up API, which still apply. Each subscription covers this Glue Up server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `glueup_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `glueup_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `glueup_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Glue Up tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `glueup_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Glue Up MCP server page](https://usefulapi.io/glue-up/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
